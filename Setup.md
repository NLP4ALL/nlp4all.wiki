# For 0.0 version (pre change), Developer instructions

```sh
conda create -n nlp4all python=3.9
conda activate nlp4all
pip install -r requirements-dev.txt
python db_del_and_init.py
python ./run_dev.py
```

Of course you can do this without miniconda/conda but save yourself some headache!

see also: https://github.com/NLP4ALL/nlp4all/wiki/Development-Environment

# New version: Docker

first install: 

- install docker: https://www.docker.com/products/docker-desktop/
- copy / rename `app.env-example` to `app.env`
- copy / rename `db.env-example` to `db.env`

```
docker compose -f compose.yaml up -d --build
docker compose -f compose.yaml exec app flask --app nlp4all init-db
```

to monitor output:
```
docker compose logs -f
```

To destroy and rebuild (including volumes/DB) 
```
docker compose down -v
docker compose up -d --build
docker compose exec app flask --app nlp4all init-db
```

