Goals
=====

The proof of concept was done to make sure the following things are possible:
1. easy to use ORM (using SQLAlchemy)
2. ajax-based and event-based updates of page fragments (using sijax)
3. automatic events refresh (the simplest way)
4. jinja2 templates cooperating with pyslate i18n library
5. ajax-based lazily loaded tree
6. prefixing page URL with language, allowing language changes
7. ready to use account and login system

I want to use server-side templates and as little JavaScript as possible. I don't like JS and I've already tried to handle client-side translations and templates. It'd be very hard to make server easily give specific translations without making multiple requests and make it secure, so it won't be possible to ask for tags that aren't visible anywhere on the page.


Picture
=======

[[images/proof-of-concept/proof-of-concept.png]]

The picture above contains the following elements:
1. events list, autorefreshed, with speaking ability
2. texts based on character's gender
3. special formatting of some events, e.g. actions and emotes
4. two separate fragments: character list with on-click slapping and list of top slappers. Top slappers list is refreshed automatically when slapping action happens
5. Recursive tree, which is generated on the server
