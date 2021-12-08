# APIs
Our backend consists of a Django server using PostgreSQL as a database. Django's authentication system is used to authenticate users. 

## API Categories
- [User Management APIs](#user-management-apis)
- [Party Management APIs](#party-management-apis)
- [Character Sheet APIs](#character-sheet-apis)
- [Synergy APIs](#synergy-apis)

## User Management APIs

### Create Account
This API creates a new user account.

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L86)).

**Endpoint:** Python server: `PUT /user/`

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

### Login
This API logs in the user to their account.

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L86)).

**Endpoint:** Python server: `POST /user/`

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

### View User Info
This API views information about the user's account.

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L86)).

**Endpoint:** Python server: `GET /user/`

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

### View Parties
This API returns a list of all the party IDs the current user is in. 

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L109)).

**Endpoint:** Python server: `GET /parties/`

**Response Codes**
| Code | Description             |
| ---- | ----------------------- |
| 200  | Success                 |
| 400  | Improper request format |
| 401  | User not authenticated  |

**Response Body**
| Key     | Location | Type      | Description                                                         |
| ------- | -------- | --------- | ------------------------------------------------------------------- |
| -       | JSON     | String[]  | A list of all the party IDs the currently authenticated user is in  |

<hr> 

## Party Management APIs

### Create Party
This API first creates a new party (the current user joins automatically) then returns a list of all the part IDs the current user is in.

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L109)).

**Endpoint:** `POST /parties/`

**Response Codes**
| Code | Description             |
| ---- | ----------------------- |
| 200  | Success                 |
| 400  | Improper request format |
| 401  | User not authenticated  |

**Response Body**
| Key     | Location | Type      | Description                                                         |
| ------- | -------- | --------- | ------------------------------------------------------------------- |
| -       | JSON     | String[]  | A list of all the party IDs the currently authenticated user is in  |

<hr> 

### View Parties
This API returns a list of all the party IDs the current user is in. 

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L109)).

**Endpoint:** `GET /parties/`

**Response Codes**
| Code | Description             |
| ---- | ----------------------- |
| 200  | Success                 |
| 400  | Improper request format |
| 401  | User not authenticated  |

**Response Body**
| Key     | Location | Type      | Description                                                         |
| ------- | -------- | --------- | ------------------------------------------------------------------- |
| -       | JSON     | String[]  | A list of all the party IDs the currently authenticated user is in  |

<hr> 

### View Party Metadata
This API returns information about a party. The current user must belong to the party for which the ID was specified.

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L139)).

**Endpoint:** `GET /parties/<party_id>/`

**Request Parameters**
| Key       | Location          | Type     | Description             |
| --------- | ----------------- | -------- | ----------------------- |
| `party_id`| Route Parameter   | String   | The unique party code   |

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
| `id`       | String  | The user's ID       |
| `username` | String  | The user's username |

<hr> 

### Join Party
This API allows the current user to join the party of the specified id. 

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L121)).

**Endpoint:** Python server: `POST /parties/join/`

**Request Parameters**
| Key       | Location          | Type     | Description                                        |
| --------- | ----------------- | -------- | -------------------------------------------------- |
| `code`    | Request body JSON | String   | The unique party code                              |
| `is_dm`   | Request body JSON | Boolean  | Whether the specified member is the Dungeon Master |

**Response Codes**
| Code | Description             |
| ---- | ----------------------- |
| 201  | Success                 |
| 400  | Improper request format |
| 401  | User not authenticated  |

<hr> 

## Character Sheet APIs

### Generate Character Sheet
Generates a character sheet using machine learning. The user can optionally provide suggestions for their character's class and alignment.

This API is not yet implemented.

**Endpoint:** Python server: `POST /generate`

**Request Parameters:**
| Key          | Location          | Type     | Description                                                      |
| ------------ | ----------------- | -------- | ---------------------------------------------------------------- |
| `session`    | Session cookie    | String   | Cookie that authenticates a logged-in user                       |
| `class`      | Request body JSON | String   | A suggested class, e.g. "paladin".                               |
| `alignment`  | Request body JSON | Integer? | A suggested alignment. 0 (lawful good) through 8 (chaotic evil). |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 201  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid authentication       |

**Response Body:** The response body is a JSON `CharacterSheet`, which looks like (TODO: this is out of date):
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

<hr>

### Update Party Role/Character Sheet
This API selects (or deselects) the current user's role within a party. It also changes their character sheet if desired. 

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/b6a605cc4e8361a94209dfd95fef86a28a55e217/backend/django/app/views.py#L158))

**Endpoint:** Python server: `POST /parties/<party_code>/members/<member_id>/`

**Request Parameters**
| Key         | Location          | Type    | Description                                                                   |
| ----------- | ----------------- | ------  | ----------------------------------------------------------------------------- |
| `party_code`| Route Parameter   | String  | The unique party code                                                         |
| `member_id` | Route Parameter   | String  | The unique member ID                                                          |
| `isDM`      | Request body JSON | Boolean | Whether the specified member should be the Dungeon Master                     |
| `sheet`     | Request body JSON | [CharacterSheet](#charactersheet-json) | The character sheet to use |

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
| `sheet`    | JSON     | [CharacterSheet](#charactersheet-json) | The specified member's character sheet          |                              

<hr>

### View Member Character Sheet
Retrieves an uploaded or generated character sheet.

This API is implemented (TODO: link to code).

**Endpoint:** Python server: `GET /parties/<party_code>/members/<member_id>/`.

**Request Parameters**
| Key         | Location          | Type    | Description                                                                   |
| ----------- | ----------------- | ------  | ----------------------------------------------------------------------------- |
| `party_code`| Route Parameter   | String  | The unique party code                                                         |
| `member_id` | Route Parameter   | String  | The unique member ID                                                          |

**Response Codes:**
| Code | Description                         |
| ---- | ----------------------------------- |
| 200  | Success                             |
| 401  | Invalid authentication or member ID |

**Response Body**
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `isDM`     | JSON     | Boolean   | Whether the specified member is the Dungeon Master                           |
| `sheet`    | JSON     | [CharacterSheet](#charactersheet-json) | The specified member's character sheet          | 

<hr>

### Create NPC
This API creates an NPC.

This API is implemented (TODO: link to code).

**Endpoint:** Python server: `POST /parties/<party_code>/npcs/`

**Request Parameters**
| Key         | Location          | Type    | Description                             |
| ----------- | ----------------- | ------  | --------------------------------------- |
| `party_code`| Route Parameter   | String  | The unique party code                   |

**Response Codes**
| Code | Description                                    |
| ---- | ---------------------------------------------- |
| 200  | Success                                        |
| 401  | Invalid authentication                         |
| 403  | Not in party                                   |

**Response Body**
| Key        | Location | Type      | Description      |
| ---------- | -------- | --------- | ---------------- |
| `id`       | JSON     | Integer   | The new NPC's ID |

### List NPCs
This API lists all NPCs in a party.

This API is implemented (TODO: link to code).

**Endpoint:** Python server: `GET /parties/<party_code>/npcs/`

**Request Parameters**
| Key         | Location          | Type    | Description                             |
| ----------- | ----------------- | ------  | --------------------------------------- |
| `party_code`| Route Parameter   | String  | The unique party code                   |

**Response Codes**
| Code | Description                                    |
| ---- | ---------------------------------------------- |
| 200  | Success                                        |
| 401  | Invalid authentication                         |
| 403  | Not in party                                   |

**Response Body**
| Key        | Location | Type      | Description                               |
| ---------- | -------- | --------- | ----------------------------------------- |
| -          | JSON     | Integer[] | An array of all NPC IDs within this party |

### Update NPC Character Sheet
This API changes an NPC's character sheet.

This API is implemented (TODO: link to code).

**Endpoint:** Python server: `POST /parties/<party_code>/npcs/<npc_id>/`

**Request Parameters**
| Key         | Location          | Type    | Description                                                                   |
| ----------- | ----------------- | ------  | ----------------------------------------------------------------------------- |
| `party_code`| Route Parameter   | String  | The unique party code                                                         |
| `npc_id`    | Route Parameter   | String  | The unique NPC ID                                                             |
| `sheet`     | Request body JSON | [CharacterSheet](#charactersheet-json) | The character sheet to use                     |

**Response Codes**
| Code | Description                                    |
| ---- | ---------------------------------------------- |
| 200  | Success                                        |
| 400  | Improper request format                        |
| 401  | Invalid authentication                         |

**Response Body**
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `sheet`    | JSON     | [CharacterSheet](#charactersheet-json) | The specified NPC's character sheet             |                              

<hr>

### View NPC Character Sheet
Retrieves an uploaded or generated NPC character sheet.

This API is implemented (TODO: link to code).

**Endpoint:** Python server: `GET /parties/<party_code>/npcs/<npc_id>/`.

**Request Parameters**
| Key         | Location          | Type    | Description                                                                   |
| ----------- | ----------------- | ------  | ----------------------------------------------------------------------------- |
| `party_code`| Route Parameter   | String  | The unique party code                                                         |
| `npc_id`    | Route Parameter   | String  | The unique NPC ID                                                             |

**Response Codes:**
| Code | Description                         |
| ---- | ----------------------------------- |
| 200  | Success                             |
| 401  | Invalid authentication or NPC ID    |

**Response Body**
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `sheet`    | JSON     | [CharacterSheet](#charactersheet-json) | The specified NPC's character sheet             | 

<hr>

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
Analyzes spell synergy using ML.

This API is not yet implemented.

**Endpoint:** Python server: `POST /parties/<party code>/analyze-synergy`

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
| Key        | Location | Type       | Description                                                                             |
| ---------- | -------- | ---------- | --------------------------------------------------------------------------------------- |
| `synergy`  | JSON     | Float      | The synergy of the party's spells, ranging from 0 (no synergy) to 100 (maximal synergy) |

# Third-party SDKs
Our front-end is written in Swift, and we use only built-in SDKs there.

We do plan to use various third-party dependencies within our backend — see [here](https://github.com/danlliu/letteamnamestringnil/wiki/Getting-Started#third-party-dependencies-1) and [here](https://github.com/danlliu/letteamnamestringnil/wiki/Getting-Started#third-party-dependencies-2) for more information.