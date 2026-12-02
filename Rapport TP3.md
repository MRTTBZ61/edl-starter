# 🚀 Rapport TP 3 : Base de Données et Déploiement en Production

---

## ✍️ Exercice 1 : Installer les Dépendances PostgreSQL

Ajout de SQLAlchemy et du driver PostgreSQL (`psycopg[binary]`) dans le backend :

```bash
cd backend
uv add sqlalchemy "psycopg[binary]"
```

---

## ✍️ Exercice 2 : Configurer la Base de Données

### Fichier `backend/src/database.py`

```python
import os
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

# Lire l'URL de la base de données depuis les variables d'environnement
DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///./taskflow.db")

# Configuration du moteur SQLAlchemy
if DATABASE_URL.startswith("sqlite"):
    # SQLite (développement local)
    engine = create_engine(
        DATABASE_URL,
        connect_args={"check_same_thread": False}
    )
else:
    # PostgreSQL (production)
    engine = create_engine(
        DATABASE_URL,
        pool_size=5,
        max_overflow=10,
        pool_pre_ping=True,
        connect_args={"connect_timeout": 10}  # abandonne après 10 s si la base ne répond pas
    )

# Factory de sessions
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

# Base pour les modèles ORM
Base = declarative_base()


def get_db():
    """Générateur qui fournit une session de base de données."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()


def init_db():
    """Initialise la base de données en créant toutes les tables."""
    from . import models  # Import des modèles pour créer les tables
    Base.metadata.create_all(bind=engine)
```

---

## ✍️ Exercice 3 : Créer le Modèle de Données

### Fichier `backend/src/models.py`

```python
from enum import Enum
from sqlalchemy import Column, String, DateTime, Enum as SQLEnum
from sqlalchemy.sql import func

from .database import Base


class TaskStatus(str, Enum):
    """Statuts possibles d'une tâche."""
    TODO = "todo"
    IN_PROGRESS = "in_progress"
    DONE = "done"


class TaskPriority(str, Enum):
    """Priorités possibles d'une tâche."""
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"


class TaskModel(Base):
    """Modèle SQLAlchemy pour la table tasks."""
    __tablename__ = "tasks"

    id = Column(String, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    description = Column(String(1000), nullable=True)
    status = Column(SQLEnum(TaskStatus), default=TaskStatus.TODO)
    priority = Column(SQLEnum(TaskPriority), default=TaskPriority.MEDIUM)
    assignee = Column(String(100), nullable=True)
    due_date = Column(DateTime, nullable=True)
    created_at = Column(DateTime, server_default=func.now())
    updated_at = Column(DateTime, server_default=func.now(), onupdate=func.now())
```

---

## ✍️ Exercice 4 : Migrer l'Application vers PostgreSQL

### Étape 1 : Imports SQLAlchemy et CORS (`backend/src/app.py`)

```python
import uuid
from fastapi import Depends
from pydantic import ConfigDict
from sqlalchemy.orm import Session
from sqlalchemy import text

from .database import get_db, init_db
from .models import TaskModel, TaskStatus, TaskPriority

from fastapi.middleware.cors import CORSMiddleware
import os
```

### Étape 2 : Nettoyage du code obsolète

On supprime `TaskStatus` et `TaskPriority` (désormais importées depuis `models.py`) ainsi que du stockage en mémoire (`tasks_db`, `next_id`, `get_next_id()`, `clear_tasks()`).

### Étape 3 : Initialisation des tables au démarrage (`lifespan`)

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    """Runs once at startup (before yield) and once at shutdown (after yield)."""
    logger.info("🚀 TaskFlow backend starting up...")
    init_db()  # Crée les tables si elles n'existent pas
    logger.info("✅ Database initialized")
    yield
    logger.info("🛑 TaskFlow backend shutting down...")
```

### Étape 3b : Middleware CORS

```python
# Configuration CORS pour le frontend
cors_origins_str = os.getenv("CORS_ORIGINS", "http://localhost:5173,http://localhost:3000")
# strip() enlève les espaces, rstrip("/") enlève un éventuel "/" final
cors_origins = [origin.strip().rstrip("/") for origin in cors_origins_str.split(",")]

app.add_middleware(
    CORSMiddleware,
    allow_origins=cors_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### Étape 4 : Adaptation du modèle Pydantic `Task`

```python
class Task(BaseModel):
    """Model for task response."""
    id: str  # Changé en str pour UUID
    title: str
    description: Optional[str] = None
    status: TaskStatus
    priority: TaskPriority
    assignee: Optional[str] = None
    due_date: Optional[datetime] = None
    created_at: datetime
    updated_at: datetime

    model_config = ConfigDict(from_attributes=True)  # Permet la conversion depuis SQLAlchemy
```

### Étape 5 : Migration des endpoints vers SQLAlchemy

#### `GET /health`

```python
@app.get("/health")
async def health_check(db: Session = Depends(get_db)):
    """Health check with database status."""
    try:
        db.execute(text("SELECT 1"))
        tasks_count = db.query(TaskModel).count()
        return {
            "status": "healthy",
            "database": "connected",
            "tasks_count": tasks_count
        }
    except Exception as e:
        return {"status": "unhealthy", "database": str(e)}
```

#### `GET /tasks`

```python
@app.get("/tasks", response_model=List[Task])
async def get_tasks(
    status: Optional[TaskStatus] = None,
    priority: Optional[TaskPriority] = None,
    assignee: Optional[str] = None,
    db: Session = Depends(get_db)
):
    """Get all tasks with optional filtering."""
    query = db.query(TaskModel)

    if status:
        query = query.filter(TaskModel.status == status)
    if priority:
        query = query.filter(TaskModel.priority == priority)
    if assignee:
        query = query.filter(TaskModel.assignee == assignee)

    return query.all()
```

#### `GET /tasks/{task_id}`

```python
@app.get("/tasks/{task_id}", response_model=Task)
async def get_task(task_id: str, db: Session = Depends(get_db)):
    """Get a single task by ID."""
    task = db.query(TaskModel).filter(TaskModel.id == task_id).first()
    if not task:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")
    return task
```

#### `POST /tasks`

```python
@app.post("/tasks", response_model=Task, status_code=201)
async def create_task(task_data: TaskCreate, db: Session = Depends(get_db)):
    """Create a new task."""
    if not task_data.title or not task_data.title.strip():
        raise HTTPException(status_code=422, detail="Title cannot be empty")

    task = TaskModel(
        id=str(uuid.uuid4()),
        title=task_data.title,
        description=task_data.description,
        status=task_data.status,
        priority=task_data.priority,
        assignee=task_data.assignee,
        due_date=task_data.due_date,
    )

    db.add(task)
    db.commit()
    db.refresh(task)
    logger.info(f"Task created successfully: {task.id}")
    return task
```

#### `PUT /tasks/{task_id}`

```python
@app.put("/tasks/{task_id}", response_model=Task)
async def update_task(task_id: str, updates: TaskUpdate, db: Session = Depends(get_db)):
    """Update an existing task (partial update supported)."""
    task = db.query(TaskModel).filter(TaskModel.id == task_id).first()
    if not task:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")

    update_data = updates.model_dump(exclude_unset=True)
    for field, value in update_data.items():
        setattr(task, field, value)

    db.commit()
    db.refresh(task)
    logger.info(f"Task updated successfully: {task_id}")
    return task
```

#### `DELETE /tasks/{task_id}`

```python
@app.delete("/tasks/{task_id}", status_code=204)
async def delete_task(task_id: str, db: Session = Depends(get_db)):
    """Delete a task by ID."""
    task = db.query(TaskModel).filter(TaskModel.id == task_id).first()
    if not task:
        raise HTTPException(status_code=404, detail=f"Task {task_id} not found")

    db.delete(task)
    db.commit()
    logger.info(f"Task deleted successfully: {task_id}")
```

![alt text](image-34.png)

### Checkpoint local

---

## ✍️ Exercice 5 : Adapter les Tests

### Mise à jour de `backend/tests/conftest.py`

Les tests utilisent désormais une base de données SQLite temporaire isolée grâce à `app.dependency_overrides[get_db]`, qui remplace la vraie base de données et vide la table `tasks` avant chaque test.

```python
import logging
import tempfile

import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from src.app import app
from src.database import Base, get_db
from src.models import TaskModel

# N'affiche pas chaque requête HTTP du client de test sous les tests en échec
logging.getLogger("httpx2").setLevel(logging.WARNING)

TEST_DB_FILE = tempfile.mktemp(suffix=".db")
TEST_DATABASE_URL = f"sqlite:///{TEST_DB_FILE}"

test_engine = create_engine(
    TEST_DATABASE_URL,
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)

TestSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=test_engine)


@pytest.fixture(scope="session")
def setup_test_database():
    """Crée les tables une seule fois pour tous les tests."""
    Base.metadata.create_all(bind=test_engine)
    yield
    Base.metadata.drop_all(bind=test_engine)


@pytest.fixture(autouse=True)
def clear_test_data(setup_test_database):
    """Nettoie les données entre chaque test."""
    db = TestSessionLocal()
    db.query(TaskModel).delete()
    db.commit()
    db.close()


@pytest.fixture
def client(setup_test_database):
    """Client de test avec base de données isolée."""
    def override_get_db():
        db = TestSessionLocal()
        try:
            yield db
        finally:
            db.close()

    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()


def pytest_configure(config):
    """Enregistre le marker e2e du TP 2 (exercice 6)."""
    config.addinivalue_line("markers", "e2e: mark test as end-to-end test (slow)")
```

### Checkpoint (`uv run pytest -v`)

On observe que tous les tests passent au vert. Seule la base de données a changé, pas le comportement de l'API.

![alt text](image-35.png)

---

## ✍️ Exercice 6 : Créer la Base de Données sur Supabase

### Étape 1 : Création du projet Supabase

### Étape 2 : Récupération de `DATABASE_URL` (Session pooler)

### Étape 3 : Test de la connexion en local et vérification dans Table Editor

![alt text](image-36.png)

![alt text](image-37.png)


---

## ✍️ Exercice 7 : Déployer sur Render

### Étape 1 : Déploiement du Backend (`taskflow-backend`)

### Étape 2 : Déploiement du Frontend (`taskflow-frontend`)

### Étape 3 : Configuration de `CORS_ORIGINS`

### Étape 4 : Ouverture de l'application en ligne

---

## ✍️ Exercice 8 : Vérifier le Déploiement

### Test de l'API, du Frontend et de la persistance après redémarrage

---

## ✍️ Exercice 9 : Déploiement Continu (CD)

### Configuration d'Auto-Deploy (`After CI Checks Pass`) et test en production
