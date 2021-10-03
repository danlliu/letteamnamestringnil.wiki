# APIs
## Types
- [Party Management APIs](#party-management-apis)
- [Character Sheet APIs](#character-sheet-apis)
- [DM-only APIs](#dm-only-apis)
- [Synergy APIs](#synergy-apis)

## Party Management APIs
### Create party
Creates a new party. The current user automatically joins this new party.

This API is not yet implemented.

**Endpoint:** `POST /parties`

**Request Parameters:**
| Key         | Location          | Type   | Description                                   |
| ----------- | ----------------- | ------ | --------------------------------------------- |
| `session`   | Session cookie    | String | Cookie that authenticates a logged-in user    |
| `name`      | Request body JSON | String | A name for the new party                      |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |

**Response Body**:
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `id`       | JSON     | String    | A unique identifier for the newly-created party                              |
| `name`     | JSON     | String    | The name of the party                                                        |
| `members`  | JSON     | Member[]  | An array containing a description of the current user's status in this party |
| `in_play`  | JSON     | Boolean   | Whether the party is currently playing a campaign                            |

### View user parties
Retrieves a list of all the parties to which the current user belongs.

This API is not yet implemented.

**Endpoint:** `GET /user/parties`

**Request Parameters:**
| Key         | Location          | Type   | Description                                   |
| ----------- | ----------------- | ------ | --------------------------------------------- |
| `session`   | Session cookie    | String | Cookie that authenticates a logged-in user    |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |

**Response Body**:
| Key        | Location | Type      | Description                                                           |
| ---------- | -------- | --------- | --------------------------------------------------------------------- |
| `parties`  | JSON     | String[]  | An array of the IDs of all parties to which the current user belongs. |

### View party metadata
Retrieves information about a party. The current user must belong to the party.

This API is not yet implemented.

**Endpoint:** `GET /parties/<id>`, where `<id>` is the ID of the party to view.

**Request Parameters:**
| Key         | Location          | Type   | Description                                   |
| ----------- | ----------------- | ------ | --------------------------------------------- |
| `session`   | Session cookie    | String | Cookie that authenticates a logged-in user    |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |
| 403  | Unauthorized to view party   |

**Response Body**:
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `id`       | JSON     | String    | The unique identifier of the party                                           |
| `name`     | JSON     | String    | The name of the party                                                        |
| `members`  | JSON     | Member[]  | An array containing a description of all members' statuses in this party     |
| `in_play`  | JSON     | Boolean   | Whether the party is currently playing a campaign                            |

A `Member` is a JSON object containing:
| Key        | Type    | Description                                                                                   |
| ---------- | --------| --------------------------------------------------------------------------------------------- |
| `user_id`  | String  | A unique identifier of this user                                                              |
| `sheet_id` | String? | A unique identifier of the character sheet that this member is using in this party, or `null` |
| `role`     | String? | The role that this member has in this party, either `"dungeonmaster"`, `"player"`, or `null`  |

### Join party
Attempts to join a party. Requires that the party is not `in_play`.

This API is not yet implemented.

**Endpoint:** `POST /parties/<id>/join`, where `<id>` is the ID of the party to join.

**Request Parameters:**
| Key         | Location          | Type     | Description                                   |
| ----------- | ----------------- | -------- | --------------------------------------------- |
| `session`   | Session cookie    | String   | Cookie that authenticates a logged-in user    |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |

**Response Body**:
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `id`       | JSON     | String    | The unique identifier of the party                                           |
| `name`     | JSON     | String    | The name of the party                                                        |
| `members`  | JSON     | Member[]  | An array containing a description of all members' statuses in this party     |
| `in_play`  | JSON     | Boolean   | Whether the party is currently playing a campaign                            |

### Select role in party
Selects (or deselects) the current user's role within a party. Requires that the party is not `in_play`.

This API is not yet implemented.

**Endpoint:** `POST /parties/<id>/role`, where `<id>` is the ID of the party.

**Request Parameters:**
| Key         | Location          | Type     | Description                                                        |
| ----------- | ----------------- | -------- | ------------------------------------------------------------------ |
| `session`   | Session cookie    | String   | Cookie that authenticates a logged-in user                         |
| `role`      | Request body JSON | String?  | The desired role, either `"dungeonmaster"`, `"player"`, or `null`  |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |
| 403  | User is not a party member   |

**Response Body**:
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `id`       | JSON     | String    | The unique identifier of the party                                           |
| `name`     | JSON     | String    | The name of the party                                                        |
| `members`  | JSON     | Member[]  | An array containing a description of all members' statuses in this party     |
| `in_play`  | JSON     | Boolean   | Whether the party is currently playing a campaign                            |

### Select character sheet for party
Selects (or deselects) the current user's character sheet for a party. Requires that the party is not `in_play`.

This API is not yet implemented.

**Endpoint:** `POST /parties/<id>/sheet`, where `<id>` is the ID of the party.

**Request Parameters:**
| Key         | Location          | Type     | Description                                                  |
| ----------- | ----------------- | -------- | ------------------------------------------------------------ |
| `session`   | Session cookie    | String   | Cookie that authenticates a logged-in user                   |
| `sheet_id`  | Request body JSON | String?  | A unique identifier of the character sheet to use, or `null` |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |
| 403  | User is not a party member   |

**Response Body**:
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

**Endpoint:** `POST /parties/<id>/start`, where `<id>` is the ID of the party.

**Request Parameters:**
| Key         | Location          | Type     | Description                                                  |
| ----------- | ----------------- | -------- | ------------------------------------------------------------ |
| `session`   | Session cookie    | String   | Cookie that authenticates a logged-in user                   |

**Response Codes:**
| Code | Description                  |
| ---- | ---------------------------- |
| 200  | Success                      |
| 400  | Improper request format      |
| 401  | Invalid session cookie       |
| 403  | User is not a party member   |

**Response Body**:
| Key        | Location | Type      | Description                                                                  |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `id`       | JSON     | String    | The unique identifier of the party                                           |
| `name`     | JSON     | String    | The name of the party                                                        |
| `members`  | JSON     | Member[]  | An array containing a description of all members' statuses in this party     |
| `in_play`  | JSON     | Boolean   | Whether the party is currently playing a campaign (will be `true`)           |

## Character Sheet APIs
### Generate character sheet
placeholder
### Upload character sheet
placeholder
### View character sheet
placeholder
### Update stats
placeholder
### Update spell casts
placeholder
### Add notes
placeholder
### Add/delete inventory items
placeholder

## DM-only APIs
### Create widget
placeholder
### View widget
placeholder

## Synergy APIs
### Classify character sheet
placeholder
### Analyze party synergy
placeholder

# Third-party SDKs
placeholder