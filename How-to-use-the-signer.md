This program signs a DNSSEC Zone using a PKCS11-compatible library. 

Its compilation requires you to have installed Go 1.12 or higher on your machine. 

This guide assumes that you have [configured correctly your Go environment](https://github.com/golang/go/wiki/SettingGOPATH)

# Compilation

1. Clone the repository and install it with `git clone https://github.com/niclabs/dhsm-signer/`
1. Retrieve the project dependencies using `go mod download`
1. Use `go build` to build the command.

# Use

`dhsm-signer` has three use modes:

## Signing DNS Zones (and creating keys)

To sign a DNS zone `zone_name`, represented by the zone file located in `zone_path` using the PKCS11 library in `<lib_location>` and saving the result in `dest_path` you must use the following command:

```bash
./dhsm-signer -p11lib <lib_location> -zone <zone_name> -file <zone_path> -output <dest_path> [-create_keys] [-nsec3 [-optout]]
```
Optional flags:
* `create_keys`: Creates a new set of keys which is used to sign the zone
* `nsec3`: Uses [NSEC3](https://tools.ietf.org/html/rfc5155) instead of [NSEC](https://tools.ietf.org/html/rfc4034).
* `optout`: If NSEC3 flag is set, sets the optout flag to 1 (optout defined [here](https://tools.ietf.org/html/rfc5155#section-6))

## Resetting Keys

To delete all keys in a PKCS11-compatible device, use this command:

```bash
./dhsm-signer -p11lib <lib_location> -reset_keys
```

## Verifying RRSIG in Zones

To verify an already signed zone `zone_name` represented by a file in `zone_path`, use this command:

```bash
./dhsm-signer -p11lib <lib_location> -zone <zone_name> -file <zone_path> -verify_rrsig
```