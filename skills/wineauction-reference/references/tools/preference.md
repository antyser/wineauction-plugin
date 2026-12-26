# get_preference and save_preference

The signed-in user's settings: their wine preference note (one block of plain text about how they buy wine, their price range and the wines they like) and whether others see their tasting notes. The user can view and edit both at https://wineauction.ai/settings.

## get_preference

No inputs. Returns `{preference, updated_at, tasting_notes_public, public_name}`: the preference note as text and its last change as an ISO 8601 time, both `null` when nothing is saved; whether everyone sees all of the user's tasting notes; and the name shown on them.

## save_preference

Send only the settings to change, at least one.

| Input | Type | Notes |
| --- | --- | --- |
| `preference` | string | The whole note, at most 5,000 characters (an emoji counts as 2). Replaces the saved note; an empty string clears it. |
| `tasting_notes_public` | boolean | `true` shows all of the user's tasting notes, past and future, to everyone; `false` hides them all. |
| `public_name` | string | 2 to 40 characters, the name others see. Needed the first time notes become public. Ask the user; never use an email. |

Returns the same fields as `get_preference`, with leading and trailing spaces trimmed from the note; after a clear `preference` and `updated_at` are `null`. Show the user the returned text. Call only after the user agrees to the exact text or setting.

Both tools need a signed-in account; without one they return `AUTH_REQUIRED`. A note over the limit returns `invalid_input`. `PUBLIC_NAME_REQUIRED` means notes cannot become public without a name. `PREFERENCE_UNAVAILABLE` means the store failed: try once more, then tell the user it could not be saved and that they can paste the note at https://wineauction.ai/settings.
