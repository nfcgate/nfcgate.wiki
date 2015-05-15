| Device        | Chip          | HCE | 
| ------------- |:-------------:| :------------------:
| Nexus 4      | Broadcom BCM20793    | Yes |
| Nexus 5      | Broadcom BCM20793M    | Yes |
| Nexus S      | NXP PN544 | No |
| Nexus 7 (2012) |  	NXP PN65 | No (?) |
| Nexus 7 (2013) Max | Broadcom | Yes |
| Galaxy S III Uwe| NXP PN544 | No |
| One Plus One | NXP PN544 | Yes |

Source: http://en.wikipedia.org/wiki/List_of_NFC-enabled_mobile_devices

In general newer models always seem to be shipped with a Broadcom chip.

The libs for the relevant chips are:
* Broadcom: libnfc-nci
* NXP: libnfc-nxp