This page contains documentation of the `b6::Device` class.

### `b6::Device::Device()` constructor
Initializes `libusb`, unloads the kernel driver if necessary (GNU/Linux only), claims the charger's USB interface and
requests information about the charger (core type, hw version, etc...).

### `b6::Device::~Device()` destructor
Releases the charger's USB interface, re-attaches the kernel driver if necessary and frees `libusb`.

### [`b6::SysInfo`][s_sysInfo]` b6::Device::getSysInfo()`
Reads current system settings from the charger.

| name     | type                       | description                          |
| -------- | -------------------------- | ------------------------------------ |
| @returns | [`b6::SysInfo`][s_sysInfo] | system settings saved in the charger |

### [`ChargeInfo`][s_chargeInfo]` b6::Device::getChargeInfo()`
Reads current charging information from the charger.

| name     | type                             | description                |
| -------- | -------------------------------- | -------------------------- |
| @returns | [`b6::ChargeInfo`][s_chargeInfo] | current charge information |

### [`ChargeProfile`][s_chargeProfile]` b6::Device::getDefaultChargeProfile(BATTERY_TYPE type)`
Gets a sane (in my opinion) default charging profile for a battery type.

| name     | type                                   | description                          |
| -------- | -------------------------------------- | ------------------------------------ |
| `type`   | `BATTERY_TYPE`                         | type of battery that will be charged |
| @returns | [`b6::ChargeProfile`][s_chargeProfile] | default charging profile for `type`  |

## Device information
### `std::string b6::Device::getCoreType()`
Returns the core type/version of the charger (basically the model).

| name     | type          | description               |
| -------- | ------------- | ------------------------- |
| @returns | `std::string` | charger core type/version |

### `int b6::Device::getUpgradeType()`
I have no idea what this is. 

| name     | type  | description |
| -------- | ----- | ----------- |
| @returns | `int` | no idea     |

### `int b6::Device::getLanguageID()`
Presumably gets the UI language id. Returns 1 for English.

| name     | type  | description |
| -------- | ----- | ----------- |
| @returns | `int` | language id |

### `int b6::Device::getCustomerID()`
I have no idea what this is. Not the serial number displayed in the charger's UI.

| name     | type  | description |
| -------- | ----- | ----------- |
| @returns | `int` | no idea     |

### `double b6::Device::getHWVersion()`
Returns hardware revision number.

| name     | type     | description      |
| -------- | -------- | ---------------- |
| @returns | `double` | hardware version |

### `double b6::Device::getSWVersion()`
Returns firmware version.

| name     | type     | description      |
| -------- | -------- | ---------------- |
| @returns | `double` | firmware version |

### `bool b6::Device::isEncrypted()`
I have no idea what this is. 

| name     | type   | description |
| -------- | ------ | ----------- |
| @returns | `bool` | no idea     |

### `int b6::Device::getCellCount()`
Returns the maximum number of cells the charger supports (6 or 8).

| name     | type  | description                                      |
| -------- | ----- | ------------------------------------------------ |
| @returns | `int` | maximum number of cells supported by the charger |

**TODO: in progress**

[s_sysInfo]: https://github.com/maciek134/libb6/wiki/Structures#sysinfo  "SysInfo documentation"
[s_chargeInfo]: https://github.com/maciek134/libb6/wiki/Structures#chargeinfo  "ChargeInfo documentation"
[s_chargeProfile]: https://github.com/maciek134/libb6/wiki/Structures#chargeprofile  "ChargeProfile documentation"