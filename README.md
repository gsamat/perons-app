# Perons

An iPhone departure board for one journey on the Latvian rail network.

Pick the station you travel from and the station you travel to — any two of the
141 stations Vivi serves. After that it is one glance: the next trains between
them, how long you have, when you arrive at the other end, and how late the
train is if it is already running and running late.

It is not a journey planner and has no search box on the main screen. It is the
board you wanted, already open and pointed the right way: toward town in the
morning, toward home in the evening, chosen by whichever of your stations you
are nearest.

Latvian, English and Russian. iPhone, iOS 17 and later.

## Where the data comes from

Both halves are published openly by **AS Pasažieru vilciens (Vivi)**, and
neither needs a key or an account:

- **Timetable** — the GTFS feed at `https://vivi.lv/uploads/GTFS.zip`, also
  listed on Latvia's open data portal, [data.gov.lv](https://data.gov.lv/).
  Downloaded at most once a day and cached on the device, so the app works
  without a connection.
- **Delays** — the GTFS-realtime TripUpdates feed at
  `https://modus.pv.lv/transit_realtime.RealTime/GetFeedTripUpdate`, polled
  every 45 seconds while the app is open.

Vivi reports a train only once it is running, so most rows on a board carry no
live status. The app says nothing about those rather than claiming they are on
time — the absence of a status is the honest statement that nobody has reported
on that train yet.

The data is provided as is, with no guarantee of accuracy. Check the departure
screens at the station before you travel.

**Perons is an independent app.** It is not endorsed by, affiliated with or
operated by AS Pasažieru vilciens.

## Privacy

Nothing is collected. No account, no analytics, no advertising, no tracking, no
third-party SDKs, and no server run by the developer. Your stations and your
location never leave the phone.

See [PRIVACY.md](PRIVACY.md) — English, latviešu, русский.

## Support

Something wrong with a board? The most useful report names the two stations, the
departure time you were looking at, and what the platform screens said instead.

Samat Galimov — [s@samat.me](mailto:s@samat.me)
