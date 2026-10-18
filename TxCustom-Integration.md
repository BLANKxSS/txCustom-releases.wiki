Welcome to the txCustom-releases wiki!
# txCustom integration for other resources

How another resource checks an admin's permissions and adds its own row to the in-game menu.

Everything here is a **server-side** export on the `monitor` resource (that is txAdmin's resource
name — the folder may be called something else, the resource is `monitor`).

```lua
exports['monitor']:txcHasPermission(source, 'txcustom.money.manage')
```

There are no client-side exports. A client cannot be trusted to report its own permissions, so the
check has to happen where the answer is known.

---

## Checking permissions

### Wait until txCustom is up

`txcIsReady()` is false until txAdmin has finished booting and the admin list exists. Every other
export returns "no permission" before that, which is safe but indistinguishable from a genuine
denial — so gate on it if you register commands at resource start.

```lua
if not exports['monitor']:txcIsReady() then
    print('txCustom is not ready yet')
    return
end
```

### The exports

| Export | Returns | Use it for |
|---|---|---|
| `txcIsReady()` | `boolean` | Is txCustom up yet |
| `txcIsAdmin(source)` | `boolean` | Is this player an admin at all |
| `txcHasPermission(source, perm)` | `boolean` | One permission |
| `txcHasAnyPermission(source, list)` | `boolean` | Holds **at least one** of them |
| `txcHasAllPermissions(source, list)` | `boolean` | Holds **every** one of them |
| `txcCheckPermissions(source, list)` | `table` | Several answers in one call |
| `txcGetPermissions(source)` | `table` | The admin's full permission list |

There is no wildcard permission - each export answers for the exact id you pass, and an id nobody
holds returns `false`. A master account is sent every registered permission, so it still passes
every check, by name.

### Examples

```lua
-- One permission
RegisterCommand('givecar', function(source)
    if not exports['monitor']:txcHasPermission(source, 'txcustom.vehicles.manage') then
        return TriggerClientEvent('chat:addMessage', source, { args = { 'No permission.' } })
    end
    -- ...
end)

-- Either of two will do
local canModerate = exports['monitor']:txcHasAnyPermission(source, {
    'players.kick',
    'players.ban',
})

-- Both are required
local canWipe = exports['monitor']:txcHasAllPermissions(source, {
    'txcustom.characters.delete',
    'txcustom.money.manage',
})
```

### Asking several questions at once

Calling `txcHasPermission` in a loop reads the admin's permission list once per call and crosses
the resource boundary once per call. `txcCheckPermissions` does both once, and every id you asked
for is present in the result:

```lua
local perms = exports['monitor']:txcCheckPermissions(source, {
    'txcustom.money.manage',
    'txcustom.inventory.write',
    'players.ban',
})

if perms['txcustom.money.manage'] then --[[ ... ]] end
if perms['players.ban'] then --[[ ... ]] end
```

### Two behaviours worth knowing

**A non-admin is never an error.** Every export returns `false` (or an empty table) for a player
who is not an admin, an unknown `source`, or a malformed argument. You never need `pcall`.

**`txcHasAllPermissions(source, {})` returns `false`, not `true`.** An empty requirement list is
far more likely to be a bug in the calling code than a deliberate "no permissions needed", and
granting access there is the wrong way to be wrong. If you mean "anyone", do not call it.

### Which permission id?

Built-in ids are listed in [`permissions.md`](permissions.md). txCustom adds its own under the
`txcustom.` prefix — `txcustom.money.manage`, `txcustom.inventory.write`,
`txcustom.characters.delete`, and so on; the full list is in the panel under **Admins & Roles →
the permission matrix**.

You can also register **your own** ids under **Admins & Roles → Custom IDs**, then check them
exactly like any built-in one:

```lua
exports['monitor']:txcHasPermission(source, 'myserver.races.manage')
```

Register the id first — an id txCustom has never heard of simply returns `false` for everyone,
which looks identical to a permission nobody has been granted.

---

## Adding your own menu option

### Register when txCustom asks, not when your script starts

**Do this, or your row will sometimes be missing until you restart your script:**

```lua
AddEventHandler('txcustom:menuApiReady', function()
    exports['monitor']:txcAddMenuOption({ id = 'myscript.start_race', label = 'Start Race',
        event = 'myscript:server:startRace' })
end)
```

Resource start order is not guaranteed. If your script starts **before** `monitor`, the export does
not exist yet — `exports['monitor']:txcAddMenuOption(...)` errors, your registration is lost, and
the row is missing until something restarts your script. That is exactly the "sometimes I have to
restart it" symptom.

`txcustom:menuApiReady` removes the guesswork: txCustom fires it when the menu API is up, and again
whenever another resource starts, so you register in response instead of hoping you started late
enough. Registering is idempotent — it replaces your own entry — so it is safe to do this *and*
register at your own start-up.

### The call itself

Any resource can put a row in the in-game menu:

```lua
exports['monitor']:txcAddMenuOption({
    id          = 'myscript.start_race',           -- required, unique
    label       = 'Start Race',                    -- required, shown in the menu
    description = 'Starts the street race at the docks',
    permission  = 'myserver.races.manage',         -- optional, on top of txcustom.menu.open
    event       = 'myscript:server:startRace',     -- required, fired server-side
})
```

Returns `true`, or `false` plus a reason string.

### What happens when an admin picks it

Your event fires **server-side**, with the admin's `source` as the first argument:

```lua
AddEventHandler('myscript:server:startRace', function(adminSource, optionId)
    -- adminSource is supplied by txCustom, not by the client.
    print(('%s started the race'):format(GetPlayerName(adminSource)))
end)
```

> **Use `AddEventHandler`, not `RegisterNetEvent`.**
> txCustom fires this with `TriggerEvent`, which is server-local — `AddEventHandler` is all you
> need. `RegisterNetEvent` would *also* work, but it additionally makes the event callable **by
> clients**, and a client calling it directly chooses the first argument. Any player could then
> fire your handler with someone else's `source` and skip every permission check on the way in.

### A row with several choices

Add `choices` and the row becomes a **left/right selector**, exactly like the built-in multi-action
rows — one row in the menu, `<` and `>` to cycle, Enter to run the selected one:

```lua
exports['monitor']:txcAddMenuOption({
    id      = 'myscript.weather',
    label   = 'Set Weather',
    event   = 'myscript:server:setWeather',
    choices = {
        { value = 'clear',   label = 'Clear' },
        { value = 'rain',    label = 'Rain'  },
        'thunder',                             -- shorthand: the value doubles as the label
    },
})
```

The chosen value arrives as the **third** argument:

```lua
AddEventHandler('myscript:server:setWeather', function(adminSource, optionId, choice)
    -- choice is 'clear', 'rain' or 'thunder' - never anything else. See below.
    SetWeather(choice)
end)
```

**You do not need to re-validate `choice`.** The client picks it, so txCustom checks it against the
list *you registered* before firing: a value that is not in that list is refused and your handler is
never called. That is what makes it safe to use directly as a table key, a command argument, or a
database value — the one place a menu row could otherwise have let a client pass you arbitrary text.

Rules for `choices`:

- 1–25 entries, each value and label at most 64 characters.
- Values must be unique, or the selection would be ambiguous coming back.
- A malformed list is **refused outright** (`false` plus a reason) rather than degraded to a plain
  row — a group that silently lost its choices would fire your event with no value at all.
- A choice with no `label` displays its `value`.

### Several resources sharing one row

More than one resource can register against the **same `id`** to build a combined row. Each one
contributes its own choices, and each choice fires **its own resource's event**:

```lua
-- in resource "weather_ctl"
exports['monitor']:txcAddMenuOption({
    id = 'server.tools', label = 'Server Tools',
    event = 'weather_ctl:apply', choices = { 'clear', 'storm' },
})

-- in resource "traffic_ctl", completely separately
exports['monitor']:txcAddMenuOption({
    id = 'server.tools', label = 'Server Tools',
    event = 'traffic_ctl:apply', choices = { 'no_traffic', 'rush_hour' },
})
```

The admin sees **one** row, `Server Tools`, cycling `clear → storm → no_traffic → rush_hour`.
Picking `storm` fires `weather_ctl:apply`; picking `rush_hour` fires `traffic_ctl:apply`. Neither
resource needs to know the other exists.

How a shared row behaves:

- **Both must use `choices`.** A plain row is a single event behind a single button — two of them
  on one id would give no way to say which was meant, so the second registration is refused.
- **A value already taken by another resource is refused**, with a reason naming that resource.
  It is not silently dropped or overwritten.
- **The row's name comes from the contributing resource whose name sorts first**, so it is the
  same on every client and does not shuffle when an unrelated resource restarts. If that resource
  stops, the next one simply takes over naming the row.
- **`permission` is applied per choice.** Each contributor's permission hides only *its own*
  entries, so one strict contributor cannot hide another's choices — or the whole row.
- **`txcRemoveMenuOption` only removes the caller's own contribution.** One script tidying up
  never deletes another's choices; the row survives until its last contributor is gone.
- Stopping a resource removes exactly its choices, on the same rule.

> Before this, a second registration on the same id **silently replaced the first** — and when
> that resource stopped, it took the whole row with it, including choices it never added.

That is the point of the design: txCustom validates the permission and supplies the identity, so
your handler never has to trust anything the client said — as long as you do not open the event up
to clients yourself.

### What txCustom checks before firing

1. The id exists in its own table. The client sends **only an id**, so this can never be turned
   into "fire any event you like".
2. The admin holds `txcustom.menu.open`.
3. The admin holds your `permission`, if you declared one.

### Managing your options

```lua
exports['monitor']:txcRemoveMenuOption('myscript.start_race')  --> boolean
exports['monitor']:txcListMenuOptions()                        --> table of every registered option
```

### Rules and gotchas

- **`id` may not start with `txcustom.`** — reserved, so a third-party row can never impersonate a
  built-in one in the UI or in the logs.
- **Registrations are in memory only.** Register on your resource's start; anything you registered
  is dropped automatically when it stops. That is deliberate — a persisted row pointing at an
  event nobody handles any more is a dead button with no owner to fix it.
- **Re-registering the same `id` replaces _your own_ registration**, so re-running your start-up
  code is safe. It never touches another resource's contribution to that id — see
  [Several resources sharing one row](#several-resources-sharing-one-row).
- **`permission` stacks on top of `txcustom.menu.open`.** Anyone who can open the menu at all still
  needs your permission to see your row. Leave it out and the row shows for every menu user.
- Rows are sorted by `id`, so the order is stable between clients and reconnects. Pick ids you are
  happy to sort by.

---

## Driving FiveM ACE permissions from a role

A txCustom role can carry ACE grants, applied to any admin holding it for as long as they are
connected. Set them in **Admins & Roles → the role → FiveM ACE permissions**, one per line:

```
group.moderator
command.kick
car.spawn
```

- A line starting with **`group.`** adds the admin to that principal (`add_principal`), which is
  what most servers already key their existing ACEs off.
- Anything else is granted directly as an ace object (`add_ace <object> allow`).
- Roles the admin inherits contribute their entries too.

Then check it the ordinary FiveM way, from any resource:

```lua
if IsPlayerAceAllowed(source, 'car.spawn') then --[[ ... ]] end
```

**Nothing is written to `server.cfg`.** Grants are applied when the admin joins and removed when
they disconnect, so removing a role can never leave someone holding permissions after a restart.
Editing a role re-applies to everyone already connected — they do not need to reconnect.

Entries are restricted to letters, digits and `_ . : - *`. Anything containing a space or a quote
is rejected rather than escaped, because these end up in a server console command.

---

## Adding a player-modal action

Puts your own button in the player window, both in the **in-game menu** and in the **web panel**.
Call it from a server script:

```lua
exports['monitor']:txcAddPlayerAction({
    id = 'jail',                           -- unique within your resource
    label = 'Jail',
    section = 'Jail',                      -- optional heading the button is grouped under
    description = 'Sends the player to jail',
    permission = 'myserver.jail.use',      -- optional, see below
    event = 'myscript:server:jailPlayer',  -- server event fired when an admin presses it
    fields = {                             -- optional inputs the admin fills in first
        { id = 'minutes', label = 'Minutes', type = 'number' },
        { id = 'reason', label = 'Reason', type = 'text' },
        { id = 'preset', label = 'Preset', type = 'select', options = {
            { value = 'rdm', label = 'RDM', fill = { minutes = 10, reason = 'RDM' } }, -- fill prefills other fields
        } },
    },
})

AddEventHandler('myscript:server:jailPlayer', function(targetSource, adminName, id, values)
    -- targetSource: server id of the player the window is open on
    -- values: { minutes = 10, reason = 'RDM', preset = 'rdm' }
    print(('%s jailed %s for %d min: %s'):format(adminName, GetPlayerName(targetSource), values.minutes, values.reason))
end)

exports['monitor']:txcRemovePlayerAction('jail')
```

When an admin presses the button, your **server** event fires as `(targetSource, adminName, id, values)`.
It is a local server event (`AddEventHandler`, not `RegisterNetEvent`), so clients cannot fire it.

- The player must be online.
- The panel only sends the action id, never an event name, so it cannot fire arbitrary events.
- `fields` types are `number`, `text` and `select`. Every value is checked against its type before
  your event fires; a select only accepts one of its own `value`s.
- `permission` hides the button from admins without it and refuses the run. It is registered with
  txAdmin automatically, so it shows up in the role editor as `<your resource>: <label>`; grant it
  to a role there. With no `permission`, `txcustom.player.manage` is required.
- Buttons with `section = 'Jail'` get their own **Jail** tab in the in-game menu instead of
  appearing in the Actions tab.
- Every run is written to the admin log.
- Registrations are in memory only. Register on your own start (or on `txcustom:menuApiReady`);
  they are dropped when your resource stops.

---

## Adding your own webhook

Lets a script own a Discord webhook that admins manage from the txCustom **Webhooks** page.

```lua
exports['monitor']:txcRegisterWebhook({
    id = 'logs',                 -- unique within your resource
    name = 'Jail Logs',
    url = 'https://discord.com/api/webhooks/...',   -- optional
})

exports['monitor']:txcSendWebhook('logs', {
    title = 'Player jailed',
    description = 'John was jailed for 10 minutes',
    color = 0xE74C3C,
    fields = { { name = 'Admin', value = 'Sam', inline = true } },
})
```

- It appears in the panel as `<your resource> - <name>`. Admins can set or change the URL, turn it
  off or delete it there.
- Registering again never overwrites an admin's edits; it only creates a missing entry or fills in
  a URL the admin has not set yet. Leave `url` out and the admin pastes one in the panel.
- Nothing is sent while the webhook is disabled or has no URL.
- Each `txcSendWebhook` becomes its own message (no batching). Delivery is queued, retried and
  rate-limit aware.

---

## Which one should I use?

| You want | Use |
|---|---|
| To gate your own command or event | `txcHasPermission` and friends |
| Your feature to appear in the in-game menu | `txcAddMenuOption` |
| A button in the panel's player window | `txcAddPlayerAction` |
| A Discord webhook admins manage in the panel | `txcRegisterWebhook` / `txcSendWebhook` |
| Existing ACE-based resources to respect txCustom roles | ACE permissions on the role |

The first two are checked by txCustom. The third hands off to FiveM's own system, so it works with
resources that have never heard of txCustom.
