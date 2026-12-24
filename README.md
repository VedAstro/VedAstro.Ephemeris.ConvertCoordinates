# 🧭 Sky Coordinate Converter · VedAstro Ephemeris

Turn sky coordinates into a telescope pointing direction. Convert ecliptic, equatorial, and horizon coordinates.

[**Try the live API builder ↗**](https://vedastro.org/Swiss-Ephemeris-Sky-Coordinates-Altitude-Azimuth-Converter-Free-API-Builder.html) · [Explore the sky ↗](https://vedastro.org/Swiss-Ephemeris-Sky-Explorer.html) · [Run an SDK example](#-run-an-example)

[![Compass arrow pointing to 78 degrees azimuth with 26 degrees apparent altitude](./docs/example.png)](https://vedastro.org/Swiss-Ephemeris-Sky-Coordinates-Altitude-Azimuth-Converter-Free-API-Builder.html)

## Worked example

**Where should I point a telescope for a known right ascension and declination?**

Open the live builder, paste this into **Request JSON**, and run the request. You can try it without an API key.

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

The target was at **78.04° azimuth** clockwise from north and **25.85° true altitude**. The modeled apparent altitude was **25.88°**.

<details>
<summary>See the API response excerpt</summary>

Values are rounded for readability.

```json
{
  "azimuthDegrees": 78.0401086,
  "trueAltitudeDegrees": 25.84755667,
  "apparentAltitudeDegrees": 25.88045643
}
```

</details>

## Where should an observer look for a catalog target?

A sky catalog can give a direction in right ascension and declination. An observer needs a compass bearing and a height above the horizon. Converting to azimuth and altitude requires both the time and the site because Earth turns under the sky. [Swiss Ephemeris horizontal coordinates and altitude](https://www.astro.com/swisseph/swephprg.htm#swe_azalt-horizontal-coordinates-azimuth-altitude).

### Preparing a finder chart

Enter the target’s equatorial coordinates in the builder’s degree units. Convert right ascension in hours to degrees by multiplying by 15. Choose the horizontal output and enter the observing site and time. Use the north-based azimuth for the bearing and compare true and apparent altitude to see the modeled effect of atmospheric refraction.

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py point-a-telescope
```

**Node.js 22+**

```sh
npm ci
node run.cjs point-a-telescope
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **Where should I point a telescope for a known right ascension and declination?**
   Run `point-a-telescope`. Azimuth is measured from north. The altitude values give the direction above the horizon.

2. **What equatorial coordinates match this ecliptic point?**
   Run `convert-an-ecliptic-point`. Read the right ascension and declination in degrees.

3. **How does refraction shift an object a few degrees above the horizon?**
   Run `refraction-near-horizon`. Compare the true input altitude with the apparent altitude in the result.

4. **How large is the refraction correction just above the horizon?**
   Run `refraction-at-one-degree`. Read refractionDegrees and compare it with the five-degree example.

5. **How do I convert this equatorial position back to the ecliptic?**
   Run `equatorial-to-ecliptic`. Use longitudeDegrees and latitudeDegrees as the ecliptic coordinates.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java point-a-telescope
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . point-a-telescope
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart point-a-telescope
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php point-a-telescope
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)

Free API requests are rate limited. For projects that need unlimited calls, VedAstro offers an optional **$1/month plan**. [Developer API pricing](https://vedastro.org/Developer-API-Pricing.html)
