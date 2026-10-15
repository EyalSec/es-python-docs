# Machines API

These endpoints list your machines and do what the Machines page does: add, rename and delete machines, set their OS, and get their install and uninstall commands. Two public lists tell you which targets and Python versions you can pick.

## List machines {#list}

`GET /api/get_all_machines/` lists every machine on your account. It is a read.

```
GET /api/get_all_machines/
```

```bash
curl -s https://eyalsec.com/api/get_all_machines/ \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000"
```

```json
{
  "machines": [
    ["2026-07-01T00:00:00Z", "web-01", "installed", "3f6c1a52-8e0b-4d2a-9c1e-5b7d2f0a9e41",
     "ubuntu_24_04_x86_64", "bc0ef13-20260604T120000Z", "bc0ef13-20260605T080000Z",
     "3.13", false, false, false, false, "python"]
  ]
}
```

### The machine row {#machine-row}

Each machine is an array of 13 values in a fixed order. New values are only ever added at the end, so read by position.

| Index | Field | Meaning |
|---|---|---|
| 0 | `created_at` | When you added the machine. |
| 1 | `machine_name` | The name you gave it. |
| 2 | `status` | `created`, `pending`, `installed` or `failed`. See [status](../30-machines/10-machines.md#status). |
| 3 | `public_id` | The machine's handle in every other API call. See [public id](../95-help/10-glossary.md#public-id). |
| 4 | `os_type` | The distribution and architecture, such as `ubuntu_24_04_x86_64`. `auto` for an es-python machine whose build is detected when its install runs; it changes to the real target as soon as the install starts. |
| 5 | `installed_build` | The build installed on the machine. |
| 6 | `current_build` | The newest build available for this machine. When it differs from `installed_build`, an update is available (see [build badge](../30-machines/10-machines.md#build-badge)). |
| 7 | `python_version` | The Python version the machine runs, such as `3.13` (es-python). `auto` until the install decides it, like `os_type`. |
| 8 | `socket_only` | Retired. Machines added now always read `false`; some older machines may still read `true`. |
| 9 | `clone_locked` | `true` when its copy was seen running elsewhere. See [clone](../30-machines/10-machines.md#clone). |
| 10 | `stalled` | `true` when an install has sat in `pending` too long. |
| 11 | `stale_agent` | `true` when an old copy, replaced by a reinstall, is still reporting. See [old copy](../30-machines/10-machines.md#old-copy). |
| 12 | `agent_kind` | The product the machine runs: `python`. |

The machine's secret is never returned. You refer to a machine by its `public_id`.

## Add a machine {#add}

`POST /api/add_new_machine/` registers a new es-python machine. It is a write; the fields match the [Add machine](../30-machines/20-add-machine.md) form.

```
POST /api/add_new_machine/
```

Form fields:

| Field | Meaning |
|---|---|
| `machine_name` | Required. The display name. |
| `product` | `python` (the default). Your account needs es-python (403 otherwise). |
| `distro`, `arch` | Optional. Leave both out (or send `distro=auto`) to have the build detected on the host when its install runs; the machine is then stored with `os_type` `auto`. Give both to choose the build yourself: they are combined into the `os_type`, such as `ubuntu_24_04` and `x86_64` (see [supported targets](#os-types)). Giving only one of them is a 422. |
| `python_version` | `python` only. `auto` means the host's own Python version when a build exists for it, and 3.13 otherwise. When you leave the build to detection, it defaults to `auto` and any supported version is accepted (an install on a host without that version is refused by name). When you give `distro` and `arch`, it defaults to `3.13`, and a version must be available for that target (see [Python versions](#python-versions)); one that exists but is not available is a 422 naming both. |

```bash
curl -s https://eyalsec.com/api/add_new_machine/ \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000" \
  -d machine_name=web-01
```

The answer is **200** with the new machine:

```json
{ "Name": "web-01", "OsType": "auto", "Status": "created",
  "PublicID": "0b9d7e21-4c3a-4f5e-8a61-2d9c0e7f1b53", "PythonVersion": "auto", "SocketOnly": "false",
  "AgentKind": "python" }
```

With `-d distro=ubuntu_24_04 -d arch=x86_64` the same call stores that build instead, and the answer reads `"OsType": "ubuntu_24_04_x86_64"` and `"PythonVersion": "3.13"`.

A new es-python machine starts with the **socket** and **file** sources on, as machine settings (see [Sources watched from the start](../30-machines/20-add-machine.md#recommended-sources)). A source you have already set for all machines is left to that setting.

Your [machine limit](../20-account/90-plans.md#machine-limit) applies here too. At the limit the answer is **409**; an account with no plan yet has a limit of 0. Other errors: 422 for a missing or invalid field, an unknown target or Python version; 403 if es-python is not enabled on your account. `SocketOnly` is always `"false"`, and a `socket_only` field you send is ignored.

## Set a machine's OS {#set-os}

`POST /api/set_machine_os/` changes the distribution and architecture a machine is installed for. It is a write; see [Set OS](../30-machines/50-manage-machines.md#set-os).

```
POST /api/set_machine_os/
```

Form fields: `machine_name` (the display name), `distro` and `arch`, all required. An unknown target is a 422, and a name that is not one of your machines is a 404. Setting the OS of a machine whose build was left to detection fixes the build to the one you set; its `python_version` stays as it was.

```bash
curl -s https://eyalsec.com/api/set_machine_os/ \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000" \
  -d machine_name=web-01 -d distro=debian_12 -d arch=aarch64
```

```json
{ "machine_name": "web-01", "os_type": "debian_12_aarch64" }
```

## Rename a machine {#rename}

`POST /api/rename_machine/` gives a machine a new display name. It is a write; see [Rename](../30-machines/50-manage-machines.md#rename).

```
POST /api/rename_machine/
```

JSON body: `public_id` and `machine_name`, both required. The name is trimmed and must then be 1 to 128 characters (422 otherwise). A machine that is not yours is a 404.

```bash
curl -s https://eyalsec.com/api/rename_machine/ \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000" \
  -H "Content-Type: application/json" \
  -d '{"public_id":"3f6c1a52-8e0b-4d2a-9c1e-5b7d2f0a9e41","machine_name":"db-primary"}'
```

```json
{ "public_id": "3f6c1a52-8e0b-4d2a-9c1e-5b7d2f0a9e41", "machine_name": "db-primary" }
```

## Delete a machine {#delete}

`POST /api/delete_machine/` removes a machine and every event it reported. It is a write, it cannot be undone, and it answers **204** with no body. See [Delete](../30-machines/50-manage-machines.md#delete).

```
POST /api/delete_machine/
```

JSON body: `public_id`. A machine that is not yours is a 404.

```bash
curl -s https://eyalsec.com/api/delete_machine/ \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000" \
  -H "Content-Type: application/json" \
  -d '{"public_id":"3f6c1a52-8e0b-4d2a-9c1e-5b7d2f0a9e41"}'
```

## Get the install command {#install-command}

`POST /api/get_eyalsec_install_script_data/` issues a one-time install secret for an es-python machine, the same thing the Machines page does when you ask for the [install command](../30-machines/30-install.md#install-command). It is a write.

```
POST /api/get_eyalsec_install_script_data/
```

JSON body: `public_id`, and `attested`, which must be `true`. `attested` is your confirmation that you are authorized to monitor that machine, the same box the dashboard asks you to tick (see [authorization](../30-machines/30-install.md#authorization)). Optional `renew`: `true` asks for a fresh command only if the machine has not started installing; a machine that is `pending`, `installed` or `failed` is then a **409** and nothing is reset (the Machines page uses this when a shown command expires).

```bash
curl -s https://eyalsec.com/api/get_eyalsec_install_script_data/ \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000" \
  -H "Content-Type: application/json" \
  -d '{"public_id":"3f6c1a52-8e0b-4d2a-9c1e-5b7d2f0a9e41","attested":true}'
```

```json
{ "secret": "<single-use-secret>", "script_path": "https://eyalsec.com/install.sh",
  "os_type": "ubuntu_24_04_x86_64", "expires_in": 600 }
```

The secret works once and expires after 10 minutes; `expires_in` is the number of seconds it has left, counted by the server. `os_type` is `auto` for a machine whose build is detected at install. On the machine, the install command posts it to `script_path` together with the host facts described in [What the command reports](../30-machines/30-install.md#host-report); the Machines page shows the exact command to run. Errors: 422 when `attested` is missing or false or the machine has no OS set, 404 for a machine that is not yours, 403 if es-python is not enabled on your account.

### Reinstall or update {#reinstall}

There is no separate reinstall endpoint: reinstalling is installing again. Call the same endpoint; if the machine is `installed`, `pending` or `failed`, it is first reset to `created` and then given a fresh secret. See [Reinstall](../30-machines/50-manage-machines.md#reinstall).

The reset clears the recorded install time, build and clone identity, and cancels any unused install secrets. The machine's name, `public_id`, configuration and events are kept. The copy already on the machine keeps reporting until the new install actually starts.

## Get the uninstall command {#uninstall-command}

`POST /api/get_uninstall_script_data/` issues a one-time secret for removing es-python from a machine, the same command the Machines page shows under [Uninstall](../30-machines/50-manage-machines.md#uninstall). It is a write.

```
POST /api/get_uninstall_script_data/
```

JSON body: `public_id`.

```bash
curl -s https://eyalsec.com/api/get_uninstall_script_data/ \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000" \
  -H "Content-Type: application/json" \
  -d '{"public_id":"3f6c1a52-8e0b-4d2a-9c1e-5b7d2f0a9e41"}'
```

```json
{ "secret": "<single-use-secret>", "script_path": "https://eyalsec.com/uninstall.sh" }
```

The secret works once and expires quickly. This is for es-python machines only: the command removes es-python and nothing else.

## Supported targets {#os-types}

`GET /api/supported_os_types/` lists the distributions and architectures you can install es-python on. It is public: it needs no key.

```
GET /api/supported_os_types/
```

```json
{ "distros": [ { "id": "ubuntu_24_04", "label": "Ubuntu 24.04 LTS",
                 "archs": ["x86_64", "aarch64"] } ] }
```

A machine's `os_type` is a distro `id` and an arch joined by `_`, such as `ubuntu_24_04_x86_64`.

## Python versions {#python-versions}

`GET /api/supported_python_versions/` lists the Python versions you can pick when adding a machine, and the default. It is public: it needs no key.

```
GET /api/supported_python_versions/?os=ubuntu_24_04_x86_64
```

```json
{ "versions": ["3.9", "3.10", "3.11", "3.12", "3.13", "3.14"], "default": "3.13" }
```

Without `os` it lists every version es-python supports. With `os` it lists only the versions available for that target, which is what `POST /api/add_new_machine/` accepts for it, so always pass `os` before creating a machine. The `default` is always one of the listed versions: when the usual default is not available for the target, it is the newest one that is. An unknown `os` is a 422.
