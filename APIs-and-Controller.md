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
| Key        | Location | Type      | Description                                       |
| ---------- | -------- | --------- | ------------------------------------------------- |
| `id`       | JSON     | String    | A unique identifier for the newly-created party   |
| `name`     | JSON     | String    | The name of the party                             |

### View user parties
placeholder
### View party metadata
placeholder
### Join party
placeholder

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