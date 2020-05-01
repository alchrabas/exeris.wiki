Outdated page where the initial decision of using flask-sijax (AJAX-based) communication in the project.
It is superseded by flask-socketio (websocket-based).

Backend
==================
1. python3
2. flask
3. flask-sijax
4. flask-login
5. flask-SQLAlchemy
    1. alembic
6. pygeoif (wkt-geometry conversion)


Frontend
==================
2. pyslate i18n  -> [link](#i18n)
3. jQuery
4. jinja2 + flask-sijax + system to refresh parts of the page -> [link](#ui)
5. bootstrap


<a name="i18n"></a>internationalization
==================
I've decided to use pyslate translation engine, because it's more powerful than any other translation system in python I know.
It was designed by me (GreeK) in order to be used for Exeris.
Exeris is mainly a text game, so correct translations in every language are absolutely necessary. Absolute minimum is to have things work for English and Polish.

profiling
=========
http://librelist.com/browser/flask/2012/7/16/flask-app-profiling-visualization/#115682331d3a17d95c22bd3244912ded

<a name="ui"></a>Keeping UI interface up-to-date
================================================
Using a library supporting asynchronous client-server communication (e.g. by websockets) has been recognized as an overkill, especially when the most popular gevent is not compatible with python 3.
It's not a real-time game and usually things are not changing dramatically in a matter of seconds.
What's why AJAX-based communication is considered enough.
After initial page is loaded, then some parts of it can be reloaded as a result of any AJAX action done by user. Server-side code after executing the action can fire UI events.
HTML page is split into separate containers (a.k.a. fragments). Every container is loaded separately and it's also possible to reload it separately. Container-specific javascript can register a listener for some UI events.
When UI event is fired, it notifies all the listeners and every listener is connected with a specific container and knows how to correctly reload this container.
All templates are server-side and jinja2 is used. It's because i18n library needs to be accessed directly in order to get the correct translations.

Example:

[[images/architecture-outdated/container_refresh_schema.png]]
