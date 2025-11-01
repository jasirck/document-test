<!-- Environment -->
py -m venv env
env\Scripts\activate
py -m pip install --upgrade pip

<!-- Install libraries -->
pip install -r requirements.txt

<!-- for checking all models imported or not ? -->
import models
from db.database import Base
print(Base.metadata.tables.keys())


<!-- For Database migration -->
alembic init migrations
alembic revision --autogenerate -m "Initial tables"
alembic upgrade head

<!-- Run -->
py main.py 