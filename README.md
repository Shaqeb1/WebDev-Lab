# WebDev Lab

A collection of independent web development exercises, from a single HTML page to React applications backed by Firebase. Each folder has its own dependencies and history. There is no root build.

## Choose a starting point

| Goal | Example | First experiment |
| --- | --- | --- |
| Study responsive layout | [Omnifood](Projects/Portfolio-Projects/Omnifood) | Open index.html and compare the navigation at mobile and desktop widths. |
| Explore a 3D scene | [Three.js basics](ThreeJS/basic) | Change one camera setting and compare the framing. |
| Trace authentication and data | [My Money](React/my-money) | Follow an invented transaction from a React form to Firestore. |
| Work with location data | [Traveller](Projects/API%20Projects/traveller) | Follow the initial coordinates into the map component. |
| Study animation | [Web Animations](Web%20Animations) | Inspect a transition and consider how to support reduced motion. |

## Run a React example locally

Choose an isolated development environment. Some examples use older versions of Create React App and may need a compatible Node release. Review the package manifest and install scripts first.

~~~sh
cd React/my-money
cp .env.example .env.local
# Fill in your disposable Firebase web project settings before starting.
npm ci
npm start
~~~

In PowerShell use Copy-Item .env.example .env.local. Enable the authentication provider and database required by the example. Use synthetic data and restrictive rules. Other examples have their own setup and may be incomplete.

## Configuration and privacy

My Money, Cooking Ninja, both Dojo examples and Threads include blank Firebase templates. Traveller reads a browser-restricted Maps key. Values bundled into a browser app are visible to visitors. Keep privileged service credentials on a server. The fitness experiment includes a placeholder for local testing only. Use a server proxy before connecting a paid service. YelpCamp seeding uses an Unsplash access key supplied to the Node process and writes to a local database. Use a disposable database.

See [security guidance](SECURITY.md) and [contribution guidelines](CONTRIBUTING.md). If you have an older checkout, clone a fresh copy. Do not merge historical branches from before the privacy cleanup.

## Credits and reuse

This archive mixes personal exercises, course material, examples and third-party assets. Retain the original notices and check the terms in each folder before reuse. No repository-wide license is granted for third-party material.
