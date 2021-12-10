# Story Map
<img src="https://user-images.githubusercontent.com/42979377/142464080-491cecde-e4bc-4d35-ad17-583f6230f0a5.png" alt="Story map">

# Engine Architecture
<img src="https://user-images.githubusercontent.com/42979377/135918714-825ad1b4-8746-4059-a80d-b626f0dcf315.png" alt="Engine architecture block diagram">

## Overview
There are two main categories into which our engine components fall.

The first category is the Python server, which will use Django. This is where the technical difficulty of our project lies. This server will create machine learning models and provide a REST-like API to run them.

The second category is the app, which will run on users' phones in Swift. The app will access our main database, [CloudKit](#core-datacloudkit), directly. The app therefore performs most of our project's CRUD operations, and it also displays a nice UI to [the user](#user).

## Training Data
This is a database that will hold the data used to train our synergy classification and character sheet generation ML models. The database is being stored as a Pandas dataframe, as it is far less computationally expensive to work with than a traditional SQL/noSQL database. To construct this database, we will use scripts and manual work to clean data (character sheet PDFs) available on the official Dungeons & Dragons website, as well as 3rd party, player made websites like [Kassoon](https://www.kassoon.com/).  Currently, there are 18,000 character sheets being used as training data.

Initial training data was collected using Python (in the form of Jupyer Notebooks) and BeautifulSoup, or was collected manually.

## Character Sheet Generator
This program will access the [Training Data database](#training-data) as well as locally stored training data (used for initial training) and use it to create a model to generate character sheets. This component's API will allow the user to suggest certain parts of the character sheet (class, alignment, race, and level), which will be incorporated into the generation process. After a character sheet has been generated, this component will send the sheet to the [Character Sheet Handler](#character-sheet-handler), which will store it and send it to the user.

In order to follow the character creation rules of Dungeons & Dragons and to create more accurate models, creation is done is multiple stages, and certain meaningless factors are chosen at random (or pseudo-random) in order to create some variety between generated characters.

The model is modular, allowing for changes to what attributes effect different generations.  However, these changes cannot be made on the fly, due to the amount of time and processing power it takes to generate these models.

This component will be written in Python using TensorFlow, Pandas, NumPy and Keras (as part of Tensorflow) as part of our Django server.

## Player Classifier
The Player Classifier breaks generated characters up into three categories: Player Characters, Friendly NPCs, and Enemy NPCs.  This allows for the different types of characters to be viewed separately by Dungeon Masters and Players.

This component is integrated with the API, and written in Python using Django.

## Spell Analysis Handler
This program retrieves all party spells from user database and summarizes convenient information about each spell to help players identify spell synergies.

On the front-end, this component will be written in Swift and will run on users' phones. The API call is written in Python using Django. 

## Core Data/CloudKit
This component will store our app's production data (party data, character sheets, etc.). Apple's CloudKit allows us to use our users' iCloud storage to store our app data, and it also allows us to group users together in parties and make certain pieces of data accessible to all party members. This component is used by the [Character Sheet Handler](#character-sheet-handler) and [Party Handler](#party-handler) to store data.

## Character Sheet Handler
This program performs CRUD operations related to character sheets. Its API allows [the User](#user) to perform manual character sheet operations and the [Character Sheet Generator](#character-sheet-generator) to store its generated character sheets. It will store data using [CloudKit](#core-datacloudkit).

This component will be written in Swift and will run on users' phones.

## Party Handler
This program performs CRUD operations related to parties. Its API allows [the User](#user) to perform party updates and the [Player Classifier](#player-classifier) to store its synergy calculations. It will store data using [CloudKit](#core-datacloudkit).

This component will be written in Swift and will run on users' phones.

## Widget Handler
This program retrieves information to be displayed in widgets to Dungeon Masters (DMs). DMs can view a single statistic or ability of all players in their party at the same time, enabling them to easily and discretely perform checks (e.g. passive perception checks). This program retrieves character sheet data via the [Character Sheet Handler](#character-sheet-handler) and relays it to users who are DMs.

This component will be written in Swift and will run on users' phones.

## User
This program is the UI of our iOS app! It will be written in Swift and will access the [Party Handler](#party-handler) and [Widget Handler](#widget-handler) based on user input.