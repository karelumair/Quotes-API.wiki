# Quotes API

This is RESTful API for publishing Quotes along with the Author details. This also includes feature to scrape data and update it to the database.

There are total three models implemented: **Quotes**, **Authors** and **ScarpedAuthors**.

- **Quotes**: Quotes model used to store quotes with reference to Author of the Quote
- **Authors**: Author model used to store Author details.
- **ScrapedAuthors**: ScrapedAuthor model used to store partially scraped data about Authors.

**Main libraries used**:
1. [Flask-RESTful](https://flask-restful.readthedocs.io/en/latest/) - restful API library.
2. [Flask-Mongoengine](https://docs.mongoengine.org/projects/flask-mongoengine/en/latest/) - provides integration with MongoDB.
3. [Selenium](https://selenium-python.readthedocs.io/) - tool used for scraping web data.
4. Pydantic - For request body validation

## Running The Project
1. Clone repository
2. ```pip install poetry```
3. ```poetry install```
4. ```poetry run app.py```

### Celery Setup
1. Install message broker for the celery for ex. "redis"
2. Add celery broker configuration to .env file. For ex.
```
CELERY_BROKER_URL=redis://localhost
CELERY_RESULT_BACKEND=redis://localhost
```
3. Start celery worker before accessing celery tasks endpoints.
```
celery -A make_celery worker --loglevel info
```

<hr>

### Using Docker
To use docker to run application follow the steps:

1. [Install & Setup Docker](https://docs.docker.com/engine/install/)
2. Set Environment variables in the running system (ex., by updating `.bashrc` file)
```bash
export MONGODB_HOST="localhost"
export MONGODB_PORT=27017
export MONGODB_DATABASE="db_name"
export MONGODB_USERNAME="username"
export MONGODB_PASSWORD="password"
export CELERY_BROKER_URL=message_broker_url # Ex. "redis://localhost"
export CELERY_RESULT_BACKEND=message_broker_url # Ex. "redis://localhost"
export LIMITER_STORAGE_URI=message_broker_url # Ex. "redis://localhost"
export ENV="prod" # Environments: "test", "prod", "dev"
```
3. Start the application
> docker compose up --build

## Usage
<hr>

## Authors endpoint
<br>

**POST** ```/authors/```

REQUEST
```json
{
    "name": "Albert Einstein",
    "dob": "1879-03-14 00:00:00",
    "country": "Germany",
    "description": "In 1879, Albert Einstein was born in Ulm, Germany. He completed his Ph.D. at the University of Zurich by 1909. His 1905 paper explaining the photoelectric effect, the basis of electronics, earned him the Nobel Prize in 1921...."
}
```
RESPONSE
```json
{
    "_id": "63e9ce592fd2f3f282e562b4",
    "name": "Albert Einstein",
    "dob": "1879-03-14 00:00:00",
    "country": "Germany",
    "description": "In 1879, Albert Einstein was born in Ulm, Germany. He completed his Ph.D. at the University of Zurich by 1909. His 1905 paper explaining the photoelectric effect, the basis of electronics, earned him the Nobel Prize in 1921....",
    "createdOn": "2023-02-13 05:44:57.800736",
    "updatedOn": "2023-02-13 05:44:57.800745"
}
```
<br>

**PUT** ```/authors/63e9ce592fd2f3f282e562b4/```

REQUEST
```json
{
    "name": "Albert"
}
```
RESPONSE
```json
{
    "id": "63e9ce592fd2f3f282e562b4"
}
```
<br>

**DELETE** ```/authors/63e9ce592fd2f3f282e562b4/```

RESPONSE
```json
// Empty 204 Response
```
<br>

**GET** ```/authors/```

RESPONSE
```json
{
    "_id": "63bfb6768a1d693e030d61cd",
    "name": "Albert Einstein",
    "dob": "1879-03-14 00:00:00",
    "country": "Germany",
    "description": "In 1879, Albert Einstein was born in Ulm, Germany. He completed his Ph.D. at the University of Zurich by 1909. His 1905 paper explaining the photoelectric effect, the basis of electronics, earned him the Nobel Prize in 1921. His first paper on Special Relativity Theory, also published in 1905, changed the world. After the rise of the Nazi party, Einstein made Princeton his permanent home, becoming a U.S. citizen in 1940. Einstein, a pacifist during World War I, stayed a firm proponent of social justice and responsibility.",
    "createdOn": "2023-01-12 07:27:50.037000",
    "updatedOn": "2023-02-13 05:48:25.320816"
}
{
    "_id": "63bfb6768a1d693e030d61ce",
    "name": "Jane Austen",
    "dob": "1775-12-16 00:00:00",
    "country": "United Kingdom",
    "description": "Jane Austen was an English novelist whose works of romantic fiction, set among the landed gentry, earned her a place as one of the most widely read writers in English literature, her realism and biting social commentary cementing her historical importance among scholars and critics.",
    "createdOn": "2023-01-12 07:27:50.051000",
    "updatedOn": "2023-02-13 05:48:25.320920"
}
```
<br>

**GET** ```/quotes/63bfb6768a1d693e030d61ce/```

RESPONSE
```json
{
    "_id": "63bfb6768a1d693e030d61ce",
    "name": "Jane Austen",
    "dob": "1775-12-16 00:00:00",
    "country": "United Kingdom",
    "description": "Jane Austen was an English novelist whose works of romantic fiction, set among the landed gentry, earned her a place as one of the most widely read writers in English literature, her realism and biting social commentary cementing her historical importance among scholars and critics.",
    "createdOn": "2023-01-12 07:27:50.051000",
    "updatedOn": "2023-02-13 05:49:37.869891"
}
```

<hr>

## Quotes endpoint
<br>

**POST** ```/quotes/```

REQUEST
```json
{
    "quote": "Try not to become a man of success. Rather become a man of value.",
    "author": "63bfb6768a1d693e030d61ce",
    "tags": [
        "adulthood",
        "success",
        "value"
    ]
}
```
RESPONSE
```json
{
    "_id": "63e9d0c0de4c217f12948bdb",
    "quote": "Try not to become a man of success. Rather become a man of value.",
    "author": {
        "name": "Jane Austen",
        "id": "63bfb6768a1d693e030d61ce"
    },
    "tags": [
        "adulthood",
        "success",
        "value"
    ],
    "createdOn": "2023-02-13 05:55:12.930079",
    "updatedOn": "2023-02-13 05:55:12.930084"
}
```
<br>

**PUT** ```/quotes/63e9d0c0de4c217f12948bdb/```

REQUEST
```json
{
    "quote": "A day without sunshine is like, you know, night."
}
```
RESPONSE
```json
{
    "id": "63e9d0c0de4c217f12948bdb"
}
```
<br>

**DELETE** ```/quotes/63e9d0c0de4c217f12948bdb/```

RESPONSE
```json
// Empty 204 Response
```
<br>

**GET** ```/quotes/

```RESPONSE
```json
{
    "_id": "63bfc7d1ee2902be104ed523",
    "quote": "It is our choices, that show what we truly are, far more than our abilities.",
    "author": {
        "name": "Albert Einstein",
        "id": "63bfb6768a1d693e030d61cd"
    },
    "tags": [
        "change",
        "world",
        "thinking",
        "deep-thoughts"
    ],
    "createdOn": "2023-01-12 08:41:53.564000",
    "updatedOn": "2023-01-13 05:51:28.955000"
}
{
    "_id": "63bfc866ee2902be104ed525",
    "quote": "There are only two ways to live your life. One is as though nothing is a miracle. The other is as though everything is a miracle.",
    "author": {
        "name": "Albert Einstein",
        "id": "63bfb6768a1d693e030d61cd"
    },
    "tags": [
        "inspirational",
        "life",
        "live",
        "miracle"
    ],
    "createdOn": "2023-01-12 08:44:22.399000",
    "updatedOn": "2023-01-12 08:44:22.399000"
}
```
<br>

**GET** ```/quotes/63bfc866ee2902be104ed525/```

RESPONSE
```json
{
    "_id": "63bfc866ee2902be104ed525",
    "quote": "There are only two ways to live your life. One is as though nothing is a miracle. The other is as though everything is a miracle.",
    "author": {
        "name": "Albert Einstein",
        "id": "63bfb6768a1d693e030d61cd"
    },
    "tags": [
        "inspirational",
        "life",
        "live",
        "miracle"
    ],
    "createdOn": "2023-01-12 08:44:22.399000",
    "updatedOn": "2023-01-12 08:44:22.399000"
}
```


### Scraping endpoint
<hr>
In this API we are using "https://quotes.toscrape.com/" to scrape quotes data and add it to the database.

<br> <br>

**GET** ```/scrape/quotes/``` <br>
here, we are just creating authors with partial data like 'name' and link of author profile, (ScarpedAuthors) to link with each quote.

RESPONSE
```json
{
    "message": "Scraping task started!",
    "task_id": "2fd8ffe6-b632-47aa-a7f4-31a7a384da14",
}
```

**GET** ```/scrape/authors/``` <br>
here, we are updating scraped authors information by scraping author details from using author profile link.

RESPONSE
```json
{
    "message": "Scraping task started!",
    "task_id": "2fd8ffe6-b632-47aa-a7f4-31a7a384da14",
}
```

**GET** ```/scrape/tasks/2fd8ffe6-b632-47aa-a7f4-31a7a384da14/``` <br>
check status of celery tasks

RESPONSE
```json
{
    "task_status": "IN_PROGRESS"
}
```
<br>
Note:

* task_status: "PENDING" means task_id does not exists.
* task_status: "SUCCESS" means task is completed.
* task_status: "FAILED" means task failed.
