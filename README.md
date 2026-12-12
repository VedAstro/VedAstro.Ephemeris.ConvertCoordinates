# VedAstro Ephemeris · Sky Coordinate & Refraction Conversion

Transform ecliptic, equatorial, and horizontal coordinates, with atmospheric refraction when applicable. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Sky-Coordinates-Altitude-Azimuth-Converter-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `point-a-telescope` | Where should I point a telescope for a known right ascension and declination? | Azimuth is measured from north. The altitude values give the direction above the horizon. |
| `convert-an-ecliptic-point` | What equatorial coordinates match this ecliptic point? | Read the right ascension and declination in degrees. |
| `refraction-near-horizon` | How does refraction shift an object a few degrees above the horizon? | Compare the true input altitude with the apparent altitude in the result. |

For the first scenario, the SDK calls `EphemerisConvertCoordinates` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "from": "Equatorial",
  "to": "Horizontal",
  "longitudeDegrees": 80,
  "latitudeDegrees": 20,
  "observerLatitude": 23,
  "observerLongitude": 90
}
```

## Run it with an SDK

Run the commands from this repository. Replace `point-a-telescope` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py point-a-telescope
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs point-a-telescope
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java point-a-telescope
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . point-a-telescope
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart point-a-telescope
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php point-a-telescope
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
