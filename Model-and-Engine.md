# Story Map
<img src="https://user-images.githubusercontent.com/42979377/135918335-5dc3b530-9a33-46da-ac18-692407690a34.png" alt="Story map">

# Engine Architecture
<img src="https://user-images.githubusercontent.com/42979377/135918714-825ad1b4-8746-4059-a80d-b626f0dcf315.png" alt="Engine architecture block diagram">

## Training Data
This is a database that will hold the data used to train our synergy classification and character sheet generation ML models. We plan to use PostgreSQL for this database. To construct this database, we will use scripts and manual work to clean data (character sheet PDFs) available on the official Dungeons & Dragons website.

## Character Sheet Generator
This program will access the [Training Data database](#training-data) and use it to create a model to generate character sheets. This component's API will allow the user to suggest certain parts of the character sheet (race, background, etc.), which will be incorporated into the generation process. After a character sheet has been generated, this component will send the sheet to the [Character Sheet Handler](#character-sheet-handler), which will store it and send it to the user.

This component will be written in Python using TensorFlow as part of our Django server.

## Player Classifier
This program will access the [Training Data database](#training-data) and use it to create a model to classify players and quantify parties' synergy. This component's API provides only those two functions. After a player has been classified or a party's synergy has been calculated, this component will instruct the [Character Sheet Handler](#character-sheet-handler) to store the classification or synergy and reply to the user.

This component will be written in Python using TensorFlow as part of our Django server.

## Core Data/CloudKit
This component will store our app's production data (party data, character sheets, etc.). Apple's CloudKit allows us to use our user's iCloud storage to store our app data, and it also allows us to group users together in parties and make certain pieces of data accessible to all party members. This component is used by the [Character Sheet Handler](#character-sheet-handler) and [Party Handler](#party-handler) to store data.

## Character Sheet Handler
This component performs CRUD operations related to character sheets. Its API allows [the User](#user-front-end) to perform manual character sheet operations and the [Character Sheet Generator](#character-sheet-generator) to store its generated character sheets.

## Party Handler
placeholder

## Widget Handler
placeholder

## User (Front End)
placeholder