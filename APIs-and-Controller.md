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

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/7c912960aa72cc106fbe9e14eef482120fbe2919/backend/django/app/views.py#L17)).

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

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/7c912960aa72cc106fbe9e14eef482120fbe2919/backend/django/app/views.py#L17)).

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

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/7c912960aa72cc106fbe9e14eef482120fbe2919/backend/django/app/views.py#L17)).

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

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/7c912960aa72cc106fbe9e14eef482120fbe2919/backend/django/app/views.py#L52)).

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

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/7c912960aa72cc106fbe9e14eef482120fbe2919/backend/django/app/views.py#L52)).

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

### View Party Metadata
This API returns information about a party. The current user must belong to the party for which the ID was specified.

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/7c912960aa72cc106fbe9e14eef482120fbe2919/backend/django/app/views.py#L82)).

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

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/7c912960aa72cc106fbe9e14eef482120fbe2919/backend/django/app/views.py#L64)).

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

**Response Body:** The response body is a JSON `CharacterSheet`, which looks like:
<a id="charactersheet-json"></a>
| Key             | Location | Type      | Description                                                                            |
| --------------- | -------- | --------- | -------------------------------------------------------------------------------------- |
| `name`          | JSON     | String    | The name of the character                                                              |
| `class`         | JSON     | String    | The character's class, e.g. "paladin".                                                 |
| `is_npc`         | JSON     | String    |Whether the character is an NPC.                                                |
| `is_friendly`    | JSON     | String    | Whether the character is friendly. N/A for non-NPCs.                                  |
| `level`         | JSON     | Integer   | The character's level (starting at 1).                                                 |
| `race`          | JSON     | String    | The character's race, e.g. "dwarf".                                                    |
| `background`    | JSON     | String    | The character's background, e.g. "noble".                                              |
| `alignment`     | JSON     | Integer   | The character's alignment. 0 (lawful good) through 8 (chaotic evil).                   |
| `experience_points`            | JSON     | Integer   | The character's experience points.                                             |
| `inspiration`            | JSON     | Integer   | The character's inspiration.                                             |
| `proficiency_bonus`            | JSON     | Integer   | The character's proficiency bonus.                                             |
| `passive_wisdom`    | JSON     | Integer   | The character's passive wisdom/perception.                                             |
| `other_proficiencies_skills` | JSON     | String  | A list of the character's other proficiencies (e.g. "warhammers").                   |
| `armor_class` | JSON     | Integer  | The character's armor class.                 |
| `initiative` | JSON     | Integer  | The character's initiative.                 |
| `speed` | JSON     | Integer  | The character's speed.                 |
| `max_hp`        | JSON     | Integer   | The maximum number of hit points of the character.                                     |
| `cur_hp`  | JSON     | Integer   | Current hit points that the character has left.                  |
| `temp_hp`  | JSON     | Integer   | Temporary hit points that the character has from spells or abilities.                  |
| `hit_dice`      | JSON     | Integer | The number of hit dice. |
| `death_save_success`      | JSON     | Integer | The number of death save successes. |
| `death_save_failure`      | JSON     | Integer | The number of death save failures. |
| `attacks`      | JSON     | String | The character's attacks. |
| `equipment`      | JSON     | String | The character's equipment. |
| `traits`      | JSON     | String | The character's traits. |
| `ideals`      | JSON     | String | The character's ideals. |
| `bonds`      | JSON     | String | The character's bonds. |
| `flaws`      | JSON     | String | The character's flaws. |
| `features_and_traits`      | JSON     | String | The character's features and traits. |
| `age`      | JSON     | Integer | The character's age (in years). |
| `eyes`      | JSON     | String | The character's eyes (a description). |
| `height`      | JSON     | String | The character's height. |
| `weight`      | JSON     | String | The character's weight. |
| `backstory`      | JSON     | String? | The character's backstory, if any. |
| `dark_gifts`      | JSON     | String? | The character's dark gifts, if any. |
| `features`      | JSON     | String? | The character's features, if any. |
| `allies`      | JSON     | String? | The character's allies, if any. |
| `treasure`      | JSON     | String? | The character's treasure, if any. |
| `spells` | JSON | Object{} | A description of the spells that the character owns and the level of each spell. |
| `notes`      | JSON     | String? | Notes about the character, if any. |
| `abilities`  | JSON     | Integer{} | The character's scores for each stat (integers for "strength", "dexterity", etc.).     |
| `saving`  | JSON     | Boolean{} | Whether each ability is saving for the character (booleans for "strength", "dexterity", etc.).     |
| `skills`        | JSON     | Boolean{}  | The character's proficient skills (e.g. {"acrobatics": true}).                             |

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
### Analyze party synergy

This API returns a list summarizing every spell for every player in the party. This information provides useful information to identify potential spell synergies.   

This API is implemented ([views.py](https://github.com/danlliu/letteamnamestringnil/blob/4226167b1580563d40231a399d373c48bb8826e0/backend/django/app/views.py#L215)).

**Endpoint:** Python Server: `GET /parties/<party_code>/spells/`

**Request Parameters:**
| Key         | Location          | Type   | Description                                   |
| ----------- | ----------------- | ------ | --------------------------------------------- |
| `party_code`| Route Parameter   | String | The unique party code                         |

**Response Codes:**
| Code | Description                             |
| ---- | --------------------------------------- |
| 200  | Success                                 |
| 403  | Party not found or user is not a member |

**Response Body:**
| Key        | Location | Type       | Description                         |
| ---------- | -------- | ---------- | ----------------------------------- |
| `spells`   | JSON     | spells[]   | List of party spell descriptions    |

**`Spells` is a list containing**
| Key          | Type    | Description                             |
| ------------ | ------- | --------------------------------------- |
| `spell_lvl`  | String  | The spell level                         |
| `username`   | String  | The spell owner's username              |
| `spell_name` | String  | The spell name                          |
| `spell_type` | String  | The spell type (ATK, HEAL, or DEF/UTIL) |
| `damage_type`| String  | The spell damage type (ATK spells only) |
| `damage_done`| String  | The spell damage (ATK spells only)      |
| `healing`    | String  | The spell healing (HEAL spells only)    |
| `range`      | String  | The spell range (ATK/HEAL spells only)  |


<hr>

# Third-party SDKs
Our front-end is written in Swift, and we use only built-in SDKs there.

We do plan to use various third-party dependencies within our backend — see [here](https://github.com/danlliu/letteamnamestringnil/wiki/Getting-Started#third-party-dependencies-1) and [here](https://github.com/danlliu/letteamnamestringnil/wiki/Getting-Started#third-party-dependencies-2) for more information.