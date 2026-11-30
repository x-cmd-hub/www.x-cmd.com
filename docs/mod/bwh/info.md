---
url: /mod/bwh/info.md
---
# x bwh info

View detailed information about your VPS.

## Examples

Get VPS information and print to terminal

```sh
x bwh info get
```

View running VPS information

```sh
x bwh info live
```

Get VPS system information currently in use and optionally installed

```sh
x bwh info availableos
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | Get VPS information |
| [x bwh info live](#x-bwh-info-live) | View running VPS information |
| [x bwh info availableos](#x-bwh-info-availableos) | Get information about installed and available VPS systems |
| [x bwh info auditlog](#x-bwh-info-auditlog) | Returns an array with the detailed audit log shown under Audit Log in KiwiVM. |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | When you perform too many API calls in a short amount of time, KiwiVM API may start dropping your requests for a few minutes. This call allows monitoring this matter. |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | Returns a two-dimensional array with the detailed usage statistics shown under Detailed Statistics in KiwiVM. |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | Retrieve information related to service suspensions. |
| [x bwh info brief](#x-bwh-info-brief) | brief report of data usage and next reset time |


### x bwh info get

Get VPS information


- **Usage**:

```sh
x bwh info get
```

### x bwh info live

View running VPS information


- **Usage**:

```sh
x bwh info live
```

### x bwh info availableos

Get information about installed and available VPS systems


- **Usage**:

```sh
x bwh info availableos
```

### x bwh info auditlog

Returns an array with the detailed audit log shown under Audit Log in KiwiVM.


- **Usage**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

When you perform too many API calls in a short amount of time, KiwiVM API may start dropping your requests for a few minutes. This call allows monitoring this matter.


- **Usage**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

Returns a two-dimensional array with the detailed usage statistics shown under Detailed Statistics in KiwiVM.


- **Usage**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

Retrieve information related to service suspensions.


- **Usage**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

brief report of data usage and next reset time


- **Usage**:

```sh
x bwh info brief
```