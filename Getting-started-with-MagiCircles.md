![MagiCircles](http://i.imgur.com/67S7coa.png)

MagiCircles
=====

More and more video games re-use the concept of collectibles: targetting hardcore gamers, but also casual players! Catch all the pokémon, collect all the cards, finish all the quests, etc. Players spend hundreds of dollars each months trying to gather these precious in-game items.

![Example of casual games](https://i.imgur.com/x40HDo2.png)

But very often, especially on mobile platforms, the items you collect are invisible to anyone but you, and there's no in-game mechanism to see your friends' or share your collections.

![Example of advanced games](https://i.imgur.com/ErGHESu.png)

MagiCircles is an external solution for players who want to see all the in-game items they could get, keep track of their progress and collections, and easily share them with fellow players.

It's the most powerful, perfect hybrid of a database and a social network.

![Databases made social.](https://i.imgur.com/3tZdwno.png)

Its core features are:
- Collections: a powerful way to link a database table and its views item/list/add/edit
- A full-featured social network: activities, likes, comments, notifications, ...
- Customizable profiles
- Many pages provided by default: map, wiki, ...
- A default layout made with Bootstrap
- Very few lines of code required to get a full featured website
- Highly customizable to fit your needs
- Translated in many languages

![](http://i.imgur.com/DfNfUYB.png)

Technologies
-------------

- Based on [Django](https://www.djangoproject.com/)
- Uses: [Django-Rest-Framework](http://www.django-rest-framework.org/), [Tinyfy](https://github.com/tinify/tinify-python), [Bootstrap](http://getbootstrap.com/), [jQuery](https://jquery.com/), [Bower](https://bower.io/)
- And more, see `requirements.txt` and `sample_project/bower.json`

*Do you need to know all these technologies before using MagiCircles?*

**No!** Basic knowledge of Python surely helps a bit, but you don't need to learn anything else. The MagiCircles framework is based on Django, but it overrides most of its basic concepts such as views and routers. For this reason, it's recommended to dive straight into the MagiCircles documentation without taking the time to learn Django. Knowing Django models can also help, but you can learn as you learn MagiCircles.

[![](http://i.imgur.com/oQbvhxD.png)](http://i.imgur.com/oQbvhxD.png)

It's open source and open for contributions.

If you plan to create your own website using MagiCircles, you might want to know that you won't be able to monetize it, and it's probably easier for you if you join the MagiCircles family.

Join the MagiCircles family
---------------------------

We have a group of over 150 people who all work together to maintain and grow websites made with MagiCircles.

If you want to start a website with MagiCircles, we recommend you to join us:
- [The author of MagiCircles](http://db0.company) will help you develop it. No matter your level in programming, we'll make sure we get things done together.
- You'll be allowed to ask our teams of artists and designers to help you with the design of your website, as well as future graphic needs once the website starts.
- Our team of translators will translate the website for you.
- You won't need to worry about hosting the website and administrate its server and infrastructure.
- You won't need to worry about covering the server(s) cost.
- If the MagiCircles can afford it, you may be able to organize giveaways and games, which costs will be covered by the MagiCircles family.
- You'll have opportunities to meet great people who might even want to join your staff team to help you grow and maintain your website.

### [→ Join the MagiCircles family ←](https://goo.gl/forms/EDS5mAZ0eevGlpF82)

![](http://i.imgur.com/nsFXA0Z.png)

#### Not interested?

[The author of MagiCircles](http://db0.company) needs to monetize the platforms, pay for the servers and pay for the development time needed to make these websites and this framework available.

For this reason, it is not allowed to monetize your website if you are using MagiCircles yourself, outside of the MagiCircles family. Only [the author of MagiCircles](http://db0.company) is allowed to monetize websites that use MagiCircles, except when given explicit authorization.

2 MagiCollections are provided in MagiCircles, but disabled by default: `BadgeCollection` and `DonateCollection`. Both are used to monetize the websites, and you are therefore not allowed to enable them if you are not part of the MagiCircles family.

Similarly, it is not allowed to monetize a website that uses MagiCircles using any other method, including but not limited to:
- advertisement on the website itself and any other platforms that depend on the website,
- receiving money donations within the website or using an external platform for the website itself,
- activating advertisements on Disqus,
- raising funds from any kind of events or campaign,
- receiving cards or special codes that can be exchanged for money as part of the website,
- receiving money for the website.

Core concepts summary
---------------------

On MagiCircles, everything is centered around the concept of "collections".

A **collection** is a way to represent everything that can be done around items (a card, an idol, an event, etc). It includes any setting to customize that collection, and all the views you will need to manipulate them: listing, viewing, editing, etc.

In programming terms, our usage of the term "collection" is similar to the term "CRUD".

Most default pages actually use collections, and the standalone pages that don't are very rare on a MagiCircles based website.

Let's take some examples:

| | |
|-|-|
| ![](https://i.imgur.com/TJBMWwZ.png) | When you visit the homepage, you will see the latest activities that the users posted.<br>→ Well, you're actually viewing the *list view* of the *activities collection*. |
| ![](https://i.imgur.com/bn5Sa60.png) | Want to see the profile of a friend?<br><br>→Well, you're actually viewing the *item view* of the *users collection*. |
| ![](https://i.imgur.com/cNgUXY6.png) | Checking out your position in the leaderboard?<br><br>→Well, you're actually viewing the *list view* of the *accounts collection*. |
| ![](https://i.imgur.com/hrvKdUb.png) | See something suspicious and want to report it?<br><br>Well, you're view the *add view* of the *reports collection*. |

See? It's quite surprising all the things you can do with this concept!

With that in mind, here is the basic vocabulary you'll see around the documentation:

- A **model** is a python object *(read more about "objects" and "classes" in programming if you're not familiar with it)* that maps the content of a table in a database. Each kind of item (cards, events, etc) will have a model.
- A **MagiModel** is a class that you can configure to define what will be in the item (for example in a card you will have rarity, an attribute, an idol, etc). You can then perform **queries** to retrieve one or multiple model(s).
    - Example: `Card` model contains field `rarity` and `id`:
        - Get the card with id 12: `card = Card.objects.get(id=12)`
        - Get all the UR cards: `cards = Card.objects.filter(rarity='UR')`
- A **MagiCollection** is a class that contains all the settings of a collection: title, which model to use, who has permissions to see it, etc.
- MagiCollection classes have 4 **views**:
    - ListView ("see the list of all cards")
    - ItemView ("view the details of a specific card")
    - AddView ("add a new card")
    - EditView ("modify an existing card")
- You can configure these views settings as well (how many items).

Get started
-----------

### → Contributing to an existing website?

Check out the [[Developers guide]] to follow instructions to set up a local working environment.

### → Starting your own website with MagiCircles?

Head to [[Start a new website]] to discover how to get a new working website in seconds!

### → Contributing to MagiCircles?

Awesome! The guide [[Contribute to MagiCircles]] will help you go through the behind the scenes of the framework.

Table of content
================

I. **Introduction**

- [[Getting started with MagiCircles]]
- [[Developers guide]]
- [[Start a new website]]

II. **Tutorials**

1. [[Files tree]]
2. [[Collections]]
    1. [[MagiModel]]
    2. [[MagiCollection]]
        - [[Collectible]]
        - [[CuteForm]]
        - [[Item Types]]
        - [[Account collection]]
        - [[API]]
    3. [[MagiForm]]
    4. [[MagiFilters]]
    5. [[MagiField]]
3. [[Single pages]]
4. [[Configuring the navbar]]
5. [[Enable and disable existing collections and pages]]
    - [[Disable activities]]
6. [Recommendations](#recommendations)
    - [[Don't concatenate translated strings]]
    - [[Internal cache for foreign keys in models]]
    - [[Calling functions in templates]]
    - [[Utility functions for models]]
    - [[Generated Settings]]
    - [[Avoid generating translation terms for terms already available in Django framework]]

III. **API**

- [[Default collections and pages]]
- [[Website Settings]]
- [[MagiCollection Settings]]
    1. [[MagiCollection Settings - All views]]
    1. [[MagiCollection Settings - List view]]
    1. [[MagiCollection Settings - Item view]]
    1. [[MagiCollection Settings - Add view]]
    1. [[MagiCollection Settings - Edit view]]

IV. **Utils**

- [[MagiModel Utils]]
- [Python](#python)
    - [Models upload](#models-upload)
    - [Access MagiCollections](#access-magicollections)
    - [Optimize images with TinyPNG](#optimize-images-with-tinypng)
    - [Validators](#validators)
    - [Other tools](#other-tools)
- [Templates](#templates)
    - [Tools](#tools)
- [Javascript](#javascript)
    - [HTML elements with automatic Javascript behavior](#html-elements-with-automatic-javascript-behavior)
    - [Commons](#commons)

V. **More**

- [[Contribute to MagiCircles]]
- [[Migrate from MagiCircles1 to MagiCircles2]]
- [[Production Environment]]
- [[Translations]]
- [[Flaticon]]