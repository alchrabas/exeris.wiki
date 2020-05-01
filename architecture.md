# Backend

1.  python3
2.  flask
3.  flask-socketio
4.  flask-security
5.  flask-SQLAlchemy + Postgres + PostGIS
    1.  alembic
6.  shapely (wkt-geometry conversion)

# Frontend

1.  pyslate i18n
2.  React + Redux
3.  bootstrap

# internationalization

I've decided to use pyslate translation engine, because it's more powerful than any other translation system in python I know.
It was designed by me (GreeK) with plan to be used for Exeris.
Exeris is mainly a text game, so correct translations in every language are absolutely necessary. Absolute minimum is to have things work for English and Polish.

# profiling

[librelist.com/browser/flask/2012/7/16/flask-app-profiling-visualization/#115682331d3a17d95c22bd3244912ded](http://librelist.com/browser/flask/2012/7/16/flask-app-profiling-visualization/#115682331d3a17d95c22bd3244912ded)