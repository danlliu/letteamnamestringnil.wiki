# APIs
Our backend consists of a Django server using PostgreSQL as a database. Django's authentication system is used to authenticate users. 

## API Categories
- [User Management APIs](#user-management-apis)
- [Party Management APIs](#party-management-apis)
- [Character Sheet APIs](#character-sheet-apis)
- [DM-only APIs](#dm-only-apis)
- [Synergy APIs](#synergy-apis)

## User Management APIs

### Create Account - `PUT /user/`
This API creates a new user account.

**Response Codes**
| Code | Description            |
| ---- | ---------------------- |
| 200  | Success                |
| 400  | Bad request format     |
| 409  | User already exists    |

**Response Body**
| Key        | Location | Type      | Description         |
| ---------- | -------- | --------- | ------------------- |
| `id`       | JSON     | Number    | The user's ID       |
| `username` | JSON     | String    | The user's username |
| `email`    | JSON     | String    | The user's email    |

<hr>

### Login - `POST /user/`
This API logs in the user to their account.

**Response Codes**
| Code | Description                    |
| ---- | ------------------------------ |
| 200  | Success                        |
| 400  | Bad request format             |
| 401  | Incorrect username or password |

**Response Body**
| Key        | Location | Type      | Description         |
| ---------- | -------- | --------- | ------------------- |
| `id`       | JSON     | Number    | The user's ID       |
| `username` | JSON     | String    | The user's username |
| `email`    | JSON     | String    | The user's email    |

<hr>

### View User Info - `GET /user/`
This API views information about the user's account.

**Response Codes**
| Code | Description        |
| ---- | ------------------ |
| 200  | Success            |
| 400  | Bad request format |
| 401  | Not logged in      |

**Response Body**
| Key        | Location | Type      | Description         |
| ---------- | -------- | --------- | ------------------- |
| `id`       | JSON     | Number    | The user's ID       |
| `username` | JSON     | String    | The user's username |
| `email`    | JSON     | String    | The user's email    |

<hr> 

### View Parties - `GET /parties/`
This API returns a list of all the party IDs the current user is in. This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L109)). In the future, we should add additional error-handling response codes (400: Improper request format).

**Response Codes**
| Code | Description            |
| ---- | ---------------------- |
| 200  | Success                |
| 401  | User not authenticated |

**Response Body**
| Key        | Location | Type      | Description                                                         |
| ---------- | -------- | --------- | ------------------------------------------------------------------- |
| `unnamed`  | JSON     | String[]  | A list of all the party IDs the currently authenticated user is in  |

<hr> 

## Party Management APIs

### Create Party - `POST /parties/`
This API first creates a new party (the current user joins automatically) then returns a list of all the part IDs the current user is in. This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L109)). In the future, we should add additional error-handling response codes (400: Improper request format).

**Response Codes**
| Code | Description            |
| ---- | ---------------------- |
| 201  | Success                |
| 401  | User not authenticated |

**Response Body**
| Key        | Location | Type      | Description                                                         |
| ---------- | -------- | --------- | ------------------------------------------------------------------- |
| `[unnamed]`| JSON     | String[]  | A list of all the party IDs the currently authenticated user is in  |

<hr> 

### View Parties - `GET /parties/`
This API returns a list of all the party IDs the current user is in. This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L109)). In the future, we should add additional error-handling response codes (400: Improper request format).

**Response Codes**
| Code | Description            |
| ---- | ---------------------- |
| 200  | Success                |
| 401  | User not authenticated |

**Response Body**
| Key        | Location | Type      | Description                                                         |
| ---------- | -------- | --------- | ------------------------------------------------------------------- |
| `unnamed`  | JSON     | String[]  | A list of all the party IDs the currently authenticated user is in  |

<hr> 

### View Party Metadata - `GET /parties/<party_id>/`
This API returns information about a party. The current user must belong to the party for which the ID was specified. This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L139)). In the future, we should add additional error-handling response codes (400: Improper request format).

**Request Parameters**
| Key       | Location          | Type     | Description             |
| --------- | ----------------- | -------- | ----------------------- |
| `party_id`| Route Parameter   | String   | The unique party ID     |

**Response Codes**
| Code | Description                                     |
| ---- | ----------------------------------------------- |
| 200  | Success                                         |
| 401  | User not authenticated or party code is invalid |

**Response Body**
| Key        | Location | Type      | Description                                              |
| ---------- | -------- | --------- | -------------------------------------------------------- |
| `code`     | JSON     | String    | The unique party ID                                      |
| `members`  | JSON     | Member[]  | A list of IDs and usernames for all members in the party |

**`Member` is a JSON object containing**
| Key        | Type    | Description         |
| ---------- | ------- | ------------------- |
| `id`       | String  | The users ID        |
| `username` | String  | The user's username |

<hr> 

### Join Party - `POST /parties/join/`
This API allows the current user to join the party of the specified id. This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L121)).

**Request Parameters**
| Key       | Location          | Type     | Description                                        |
| --------- | ----------------- | -------- | -------------------------------------------------- |
| `code`    | Request body JSON | String   | The unique party ID                                |
| `is_dm`   | Request body JSON | Boolean  | Whether the specified member is the Dungeon Master |

**Response Codes**
| Code | Description             |
| ---- | ----------------------- |
| 201  | Success                 |
| 400  | Improper request format |
| 401  | User not authenticated  |

<hr> 

### Select Party Role - `POST /parties/<party_id>/members/<member_id>/`
This API selects (or deselects) the current user's role within a party. This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L158))

**Request Parameters**
| Key         | Location          | Type    | Description                                                                   |
| ----------- | ----------------- | ------  | ----------------------------------------------------------------------------- |
| `party_id`  | Route Parameter   | String  | The unique party ID                                                           |
| `member_id` | Route Parameter   | String  | The unique member ID                                                          |
| `isDm`      | Request body JSON | Boolean | Whether the specified member is the Dungeon Master                            |
| `sheet`     | Request body JSON | Object  | The specified member's character sheet (see character sheet APIs for details) |

**Response Codes**
| Code | Description                                    |
| ---- | ---------------------------------------------- |
| 200  | Success                                        |
| 400  | Improper request format or member not in party |
| 401  | User not authenticated                         |
| 403  | User is not in party or party does not exist   |

**Response Body**
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `isDM`     | JSON     | Boolean   | Whether the specified member is the Dungeon Master                           |
| `sheet`    | JSON     | Object    | The specified member's character sheet (see character sheet APIs for details)|                              

<hr> 

### Select character sheet for party
Selects (or deselects) the current user's character sheet for a party. Requires that the party is not `in_play`.

This API is not yet implemented.

**Endpoint:** CloudKit: `POST /parties/<id>/sheet`, where `<id>` is the ID of the party.

**Request Parameters:**
| Key         | Location          | Type     | Description                                                  |
| ----------- | ----------------- | -------- | ------------------------------------------------------------ |
| `session`   | Session cookie    | String   | Cookie that authenticates a logged-in user                   |
| `sheet_id`  | Request body JSON | String?  | A unique identifier of the character sheet to use, or `null` |

**Response Codes:**
| Code | Description                                          |
| ---- | ---------------------------------------------------- |
| 200  | Success                                              |
| 400  | Improper request format                              |
| 401  | Invalid session cookie                               |
| 404  | User is not a party member or party does not exist   |

**Response Body:**
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `id`       | JSON     | String    | The unique identifier of the party                                           |
| `name`     | JSON     | String    | The name of the party                                                        |
| `members`  | JSON     | Member[]  | An array containing a description of all members' statuses in this party     |
| `in_play`  | JSON     | Boolean   | Whether the party is currently playing a campaign                            |

### Start campaign
Starts a campaign with a party. Requires that:
- The party is not `in_play`.
- Each member has a non-null `role` and `sheet_id`.
- There is exactly one member with `role == "dungeonmaster"`.
- There is at least one member with `role == "player"`.

This API is not yet implemented.

**Endpoint:** CloudKit: `POST /parties/<id>/start`, where `<id>` is the ID of the party.

**Request Parameters:**
| Key         | Location          | Type     | Description                                                  |
| ----------- | ----------------- | -------- | ------------------------------------------------------------ |
| `session`   | Session cookie    | String   | Cookie that authenticates a logged-in user                   |

**Response Codes:**
| Code | Description                                        |
| ---- | -------------------------------------------------- |
| 200  | Success                                            |
| 400  | Improper request format                            |
| 401  | Invalid session cookie                             |
| 404  | User is not a party member or party does not exist |

**Response Body:**
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `id`       | JSON     | String    | The unique identifier of the party                                           |
| `name`     | JSON     | String    | The name of the party                                                        |
| `members`  | JSON     | Member[]  | An array containing a description of all members' statuses in this party     |
| `in_play`  | JSON     | Boolean   | Whether the party is currently playing a campaign (will be `true`)           |

## Character Sheet APIs
### Generate character sheet
Generates a character sheet using machine learning. The user can optionally provide suggestions for their character's class, background, race, and alignment.

This API is not yet implemented.

**Endpoint:** Python server: `POST /sheets/generate`

**Request Parameters:**
| Key          | Location          | Type     | Description                                                      |
| ------------ | ----------------- | -------- | ---------------------------------------------------------------- |
| `session`    | Session cookie    | String   | Cookie that authenticates a logged-in user                       |
| `class`      | Request body JSON | String?  | A suggested class, e.g. "paladin".                               |
| `background` | Request body JSON | String?  | A suggested background, e.g. "noble".                            |
| `race`       | Request body JSON | String?  | A suggested race, e.g. "dwarf".                                  |
| `alignment`  | Request body JSON | Integer? | A suggested alignment. 0 (lawful good) through 8 (chaotic evil). |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 201  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |

**Response Body:** The response body is a JSON `CharacterSheet`, which looks like:
<a id="charactersheet-json"></a>
| Key             | Location | Type      | Description                                                                            |
| --------------- | -------- | --------- | -------------------------------------------------------------------------------------- |
| `id`            | JSON     | String    | The unique identifier of the new character sheet                                       |
| `class`         | JSON     | String    | The character's class, e.g. "paladin".                                                 |
| `level`         | JSON     | Integer   | The character's level (starting at 1).                                                 |
| `xp`            | JSON     | Integer   | The character's experience points.                                                     |
| `background`    | JSON     | String    | The character's background, e.g. "noble".                                              |
| `race`          | JSON     | String    | The character's race, e.g. "dwarf".                                                    |
| `alignment`     | JSON     | Integer   | The character's alignment. 0 (lawful good) through 8 (chaotic evil).                   |
| `stats`         | JSON     | Integer{} | The character's scores for each stat (integers for "strength", "dexterity", etc.).     |
| `skills`        | JSON     | String[]  | The character's proficient skills (e.g. "acrobatics").                                 |
| `perception`    | JSON     | Integer   | The character's passive wisdom/perception.                                             |
| `proficiencies` | JSON     | String[]  | An array of the character's other proficiencies (e.g. "warhammers").                   |
| `languages`     | JSON     | String[]  | Languages that the character knows.                                                    |
| `saving_throws` | JSON     | String[]  | The character's proficient saving throws (e.g. "intelligence").                        |
| `features`      | JSON     | String[]  | An array of the character's traits (e.g. "darkvision").                                |
| `hit_dice`      | JSON     | Integer[] | A pair. The first element is the number of hit dice and the second is the type of die. |
| `max_hp`        | JSON     | Integer   | The maximum number of hit points of the character.                                     |
| `temporary_hp`  | JSON     | Integer   | Temporary hit points that the character has from spells or abilities.                  |
| `spells`        | JSON     | String[]  | An array of spells that the character knows (e.g. "sacred flame").                     |
| `equipment`     | JSON     | String[]  | An array of items that the character has (e.g. "greataxe").                            |
| `personality`   | JSON     | String    | A description of the character's personality traits.                                   |
| `ideals`        | JSON     | String    | A description of the character's ideals.                                               |
| `bonds`         | JSON     | String    | A description of the character's bonds.                                                |
| `flaws`         | JSON     | String    | A description of the character's flaws.                                                |

### Upload character sheet
Uploads an existing character sheet.

This API is not yet implemented.

**Endpoint:** CloudKit: `POST /sheets`

**Request Parameters:**
| Key          | Location          | Type            | Description                                                                         |
| ------------ | ----------------- | --------------- | ----------------------------------------------------------------------------------- |
| `session`    | Session cookie    | String          | Cookie that authenticates a logged-in user                                          |
| (many)       | Request body JSON | [CharacterSheet](#charactersheet-json) | The character sheet to upload (not including the `id` field) |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 201  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |

**Response Body:** The response body is a full JSON [`CharacterSheet`](#charactersheet-json), including its new ID.

### View character sheet
Retrieves an uploaded or generated character sheet.

This API is not yet implemented.

**Endpoint:** CloudKit: `GET /sheets/<id>`, where `<id>` is the ID of the character sheet to retrieve.

**Request Parameters:**
| Key          | Location          | Type            | Description                                                                         |
| ------------ | ----------------- | --------------- | ----------------------------------------------------------------------------------- |
| `session`    | Session cookie    | String          | Cookie that authenticates a logged-in user                                          |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |
| 404  | Character sheet not found    |

**Response Body:** The response body is a full JSON [`CharacterSheet`](#charactersheet-json).

### Update character sheet
Updates part or all of a character sheet. Note that certain parts of a character sheet may not be able to be modified if a campaign has been started with that sheet.

This API is not yet implemented.

**Endpoint:** CloudKit: `PUT /sheets/<id>`, where `<id>` is the ID of the character sheet to update.

**Request Parameters:**
| Key          | Location          | Type                                   | Description                                |
| ------------ | ----------------- | -------------------------------------- | ------------------------------------------ |
| `session`    | Session cookie    | String                                 | Cookie that authenticates a logged-in user |
| (many)       | Request body JSON | [CharacterSheet](#charactersheet-json) | The new version of the character sheet     |


**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |
| 404  | Character sheet not found    |

**Response Body:** The response body is a full JSON [`CharacterSheet`](#charactersheet-json). If successful, this will be the same as the request body.

### Remove character sheet
Deletes a character sheet. Note that this will fail if a campaign has been started with that sheet.

This API is not yet implemented.

**Endpoint:** CloudKit: `DELETE /sheets/<id>`, where `<id>` is the ID of the character sheet to remove.

**Request Parameters:**
| Key          | Location          | Type                                   | Description                                |
| ------------ | ----------------- | -------------------------------------- | ------------------------------------------ |
| `session`    | Session cookie    | String                                 | Cookie that authenticates a logged-in user |


**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 204  | Success                      |
| 400  | Could not delete sheet       |
| 401  | Invalid session cookie       |
| 404  | Character sheet not found    |

**Response Body:** The response body is empty.

## DM-only APIs
### Create widget
Creates a new widget.

This API is not yet implemented.

**Endpoint:** CloudKit: `POST /parties/<id>/widgets`, where `<id>` is the ID of the party to create the widget in.

**Request Parameters:**
| Key         | Location          | Type   | Description                                   |
| ----------- | ----------------- | ------ | --------------------------------------------- |
| `session`   | Session cookie    | String | Cookie that authenticates a logged-in user    |
| `name`      | Request body JSON | String | A name for the widget                         |
| `stat`      | Request body JSON | String | The stat to track using this widget           |

**Response Codes:**
| Code | Description                             |
| ---- | --------------------------------------- |
| 201  | Success                                 |
| 400  | Improper request format                 |
| 401  | Invalid session cookie                  |
| 403  | User is not a DM in this party          |
| 404  | Party not found or user is not a member |

**Response Body:**
| Key        | Location | Type       | Description                                          |
| ---------- | -------- | ---------- | ---------------------------------------------------- |
| `id`       | JSON     | String     | A unique identifier for the newly-created widget     |
| `name`     | JSON     | String     | The name of the widget                               |
| `stat`     | JSON     | String     | The stat to track using this widget                  |
| `values`   | JSON     | Integer?{} | Values of the stat, keyed by user ID for each player |

### View widget
Retrieves the information from a widget.

This API is not yet implemented.

**Endpoint:** CloudKit: `GET /parties/<party_ud>/widgets/<widget_id>`, where `<party_id>` is the ID of the party and `<widget_id>` is the ID of the widget.

**Request Parameters:**
| Key         | Location          | Type   | Description                                   |
| ----------- | ----------------- | ------ | --------------------------------------------- |
| `session`   | Session cookie    | String | Cookie that authenticates a logged-in user    |

**Response Codes:**
| Code | Description                             |
| ---- | --------------------------------------- |
| 200  | Success                                 |
| 400  | Improper request format                 |
| 401  | Invalid session cookie                  |
| 403  | User is not a DM in this party          |
| 404  | Party not found or user is not a member |

**Response Body:**
| Key        | Location | Type       | Description                                          |
| ---------- | -------- | ---------- | ---------------------------------------------------- |
| `id`       | JSON     | String     | A unique identifier for the widget                   |
| `name`     | JSON     | String     | The name of the widget                               |
| `stat`     | JSON     | String     | The stat tracked using this widget                   |
| `values`   | JSON     | Integer?{} | Values of the stat, keyed by user ID for each player |

## Synergy APIs
### Classify character sheet
Classifies a character sheet as a specific class using ML, ignoring the specified class.

This API is not yet implemented.

**Endpoint:** Python server: `POST /sheets/<id>/classify`, where `<id>` is the ID of the character sheet.

**Request Parameters:**
| Key         | Location          | Type   | Description                                   |
| ----------- | ----------------- | ------ | --------------------------------------------- |
| `session`   | Session cookie    | String | Cookie that authenticates a logged-in user    |

**Response Codes:**
| Code | Description                             |
| ---- | --------------------------------------- |
| 200  | Success                                 |
| 400  | Improper request format                 |
| 401  | Invalid session cookie                  |
| 404  | Character sheet not found               |

**Response Body:**
| Key        | Location | Type       | Description                                                    |
| ---------- | -------- | ---------- | -------------------------------------------------------------- |
| `class`    | JSON     | String     | The class that the ML model classifies this character sheet as |

### Analyze party synergy
Analyzes party synergy using ML.

This API is not yet implemented.

**Endpoint:** Python server: `POST /parties/<id>/analyze-synergy`, where `<id>` is the ID of the party.

**Request Parameters:**
| Key         | Location          | Type   | Description                                   |
| ----------- | ----------------- | ------ | --------------------------------------------- |
| `session`   | Session cookie    | String | Cookie that authenticates a logged-in user    |

**Response Codes:**
| Code | Description                             |
| ---- | --------------------------------------- |
| 200  | Success                                 |
| 400  | Improper request format                 |
| 401  | Invalid session cookie                  |
| 404  | Party not found or user is not a member |

**Response Body:**
| Key        | Location | Type       | Description                                                                    |
| ---------- | -------- | ---------- | ------------------------------------------------------------------------------ |
| `synergy`  | JSON     | Float      | The synergy of the party, ranging from 0 (no synergy) to 100 (maximal synergy) |

# Third-party SDKs
Our front-end is written in Swift, and we plan to use only built-in SDKs there. We plan to use CloudKit to store user and party data.

We do not plan to use any third-party web APIs.

We do plan to use various third-party dependencies within our backend — see [here](https://github.com/danlliu/letteamnamestringnil/wiki/Getting-Started#third-party-dependencies-1) and [here](https://github.com/danlliu/letteamnamestringnil/wiki/Getting-Started#third-party-dependencies-2) for more information.