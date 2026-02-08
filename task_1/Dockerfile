FROM python:3.13

ENV APP_HOME /app

WORKDIR /app

#poetry
RUN pip install --no-cache-dir poetry

COPY pyproject.toml poetry.lock ./

RUN poetry config virtualenvs.create false \
    && poetry install --no-interaction --no-ansi

COPY . .

# 8. Команда запуска
CMD ["python", "main.py"]
