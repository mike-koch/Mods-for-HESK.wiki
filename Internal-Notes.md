_These notes are being recorded during development as needed. They are not required to use Mods for HESK._

 - Location error codes:
    - E-0: Ticket created when location tracking was disabled or prior to Mods for HESK 2.3.0
    - E-1: User declined to share location (caused by error.PERMISSION_DENIED)
    - E-2: Location information unavailable (caused by error.POSITION_UNAVAILBLE)
    - E-3: Request to get location timed out (caused by error.TIMEOUT)
    - E-4: Unknown error (caused by error.UNKNOWN_ERROR)
    - E-5: User's browser does not support Geolocation API
    - otherwise, lat/lon coordinates will be provided