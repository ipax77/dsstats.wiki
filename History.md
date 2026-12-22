# History of dsstats

dsstats began in December 2018 as a small Perl script for analyzing Direct Strike replays. It grew into a desktop application, a community statistics website, and eventually the current collection of replay, rating, build, and tournament tools.

The original development is preserved in the archived [ipax77/sc2dsstats](https://github.com/ipax77/sc2dsstats) repository, including the early [`firsttry_perlgraph`](https://github.com/ipax77/sc2dsstats/tree/firsttry_perlgraph) branch. Development now continues in [ipax77/dsstats](https://github.com/ipax77/dsstats). The December 2019 Reddit post [Direct Strike – Statistics (sc2dsstats)](https://www.reddit.com/r/starcraft/comments/ecjlth/direct_strike_statistics_sc2dsstats/) provides a snapshot of the project and its community data after the first year.

## 2018–early 2019: Perl prototype

The first commit was made on 19 December 2018. The initial tool used a Perl script to process replay data decoded by Blizzard's Python [s2protocol](https://github.com/Blizzard/s2protocol). It generated GD::Graph charts for commander win rates and damage output.

The prototype soon gained a Windows interface built with XAML and .NET Framework. Early additions included time-based analysis, opponent details, damage and efficiency graphs, drag-and-drop replay handling, saved chart images, configuration, and multithreaded scanning.

**Technology:** Perl, Python and s2protocol, GD::Graph, C#, XAML, and .NET Framework 4.6.1.

## 2019: From local tool to community statistics

During 2019, sc2dsstats moved beyond static local charts:

- A C# local database stored decoded replay information.
- Commander-versus-commander, synergy, anti-synergy, timeline, and unit statistics were added.
- Multiple player names and replay folders could be configured.
- Automatic and on-the-fly scanning reduced the work needed after the first import.
- Anonymized replay statistics could be uploaded through an ASP.NET REST service.
- Brawl and other game modes were detected and could be filtered.
- An experimental matchmaking service progressed from Elo visualization to TrueSkill, queue handling, reporting, and support for different team sizes.

Replay decoding initially launched external Perl and Python processes. In May 2019 the decoding path moved to IronPython, bringing the Python s2protocol integration into the .NET application.

By the [December 2019 retrospective](https://www.reddit.com/r/starcraft/comments/ecjlth/direct_strike_statistics_sc2dsstats/), about 70 contributors had uploaded roughly 36,000 anonymized replay statistics. This shared data made global commander win-rate, popularity, synergy, and timeline analysis possible.

**Technology:** C# and XAML desktop UI, IronPython and s2protocol, local database storage, ASP.NET REST services, and server-hosted community data.

## 2020–2022: Blazor and Electron.NET

The next generation reorganized sc2dsstats as a .NET Core solution shared by a desktop client and website. The Windows application used Electron.NET with a Blazor Server UI, while the public website used Blazor WebAssembly. Shared Razor components kept replay and chart views consistent between them.

This generation added and refined features such as:

- Commander win rate, synergy, timeline, count, and damage charts.
- Replay details, player statistics, builds, game-middle charts, and database search.
- Pick/ban tools for organized games.
- Local SQLite data for the app and MySQL data on the server.
- Continued updates for new StarCraft II replay protocol versions.

Chart.js became the primary visualization library. The application continued using IronPython and s2protocol for replay decoding throughout this generation. The final releases updated the stack to .NET 6 and Electron.NET before the repository was deprecated in favor of the current dsstats project.

**Technology:** .NET Core and later .NET 6, ASP.NET Core, Electron.NET, Blazor Server, Blazor WebAssembly, Razor component libraries, Chart.js, IronPython, MySQL, and SQLite.

## 2022 onward: Reusable replay and chart libraries

Two general-purpose libraries grew out of needs first encountered in dsstats.

### s2protocol.NET

[s2protocol.NET](https://github.com/ipax77/s2protocol.NET) started in February 2022 as a .NET implementation around Blizzard's replay protocol definitions. It provided strongly typed C# models and decoding APIs while initially retaining an IronPython dependency.

The library later moved replay decoding entirely to native C#, removing the IronPython requirement. Subsequent versions added stream decoding, generated compact protocol resources, prebuilt decoder metadata, lower-allocation MPQ decompression, optimized tracker-event parsing, and `ReadOnlyMemory<byte>` APIs. It is now the replay-decoding foundation used by dsstats.

**Technology:** C#, .NET, generated protocol resources, MPQ replay decoding, JSON serialization, and BenchmarkDotNet.

### pax.BlazorChartJs

[pax.BlazorChartJs](https://github.com/ipax77/pax.BlazorChartJs) started in August 2022 to provide the typed Chart.js integration needed by dsstats. It became a reusable Blazor component library with typed chart configuration, JavaScript isolation, event forwarding, plugins, targeted updates, and browser-tested samples.

The library lets dsstats share chart components across its website, desktop app, and PWA without maintaining separate chart implementations.

**Technology:** C#, Blazor and Razor components, Chart.js, TypeScript, JavaScript isolation, and Playwright browser tests.

## Late 2022–present: The current dsstats platform

Work on the current [ipax77/dsstats](https://github.com/ipax77/dsstats) repository began in October 2022. It separated the public server, shared libraries, replay decoder, website, and clients while keeping common DTOs and UI components reusable.

Major additions and changes include:

- Player and commander ratings, rating history, expectation-to-win filters, and special leaver handling.
- A .NET MAUI Blazor Hybrid desktop app distributed through the Microsoft Store.
- The mydsstats Blazor WebAssembly PWA for browser-based local replay decoding and management.
- Local SQLite storage in the desktop app and IndexedDB storage in the PWA.
- SC2Arcade public match imports and combined ratings for broader coverage.
- Tournament Edition pick/ban and in-house session tools.
- Build statistics, replay spawn details, DS Build, and spawn playback.
- A Windows service for automatic replay processing and uploads.

The server uses an ASP.NET Core API between the clients, website, and database services. EF Core handles the production MySQL database, with provider-specific support for SQLite and PostgreSQL migrations. Expensive statistics are cached, replay uploads are queued for background processing, and rating recalculations run as background work.

In 2026, version 3 was rewritten and upgraded to .NET 10. It expanded the `All` rating type beyond normal 3v3 games and continued improving replay parsing, build details, unit matching, scan counts, and the website and client workflows.

**Technology:** .NET 10, ASP.NET Core Web API, Blazor, .NET MAUI Blazor Hybrid, Blazor WebAssembly, EF Core, MySQL, SQLite, IndexedDB, s2protocol.NET, Sc2DirectStrike.Parser, pax.BlazorChartJs, SignalR, and background services.

## Performance evolution

Performance work has followed the project through each generation:

- The original external Perl and Python processes were replaced by in-process IronPython and ultimately by native C# decoding in s2protocol.NET.
- Multithreaded initial scans, incremental scanning, and on-the-fly replay detection reduced repeated CPU and file-system work.
- Desktop and PWA clients decode and store replay data locally. Normal community uploads send compact normalized data instead of raw replay files.
- The server caches expensive statistics, queues upload jobs, and performs rating recalculation in background services to keep interactive database work responsive.
- The dsstats v3 changelog records about 50% faster replay decoding and about 90% lower memory use in the optimized decoding path.
- s2protocol.NET replaced runtime Python protocol parsing with generated compact resources, reduced reflection and decompression allocations, optimized tracker-event mapping, and added stream and `ReadOnlyMemory<byte>` APIs.
- pax.BlazorChartJs supports targeted chart changes instead of full reinitialization and binary dataset updates that avoid JSON-serializing large numeric arrays.

These changes let local clients process large replay collections with less CPU and memory pressure while reducing upload size, repeated database work, and browser rendering overhead.

## Related projects and sources

- [Current dsstats source](https://github.com/ipax77/dsstats)
- [Archived sc2dsstats source](https://github.com/ipax77/sc2dsstats)
- [Original Perl and GD::Graph branch](https://github.com/ipax77/sc2dsstats/tree/firsttry_perlgraph)
- [s2protocol.NET](https://github.com/ipax77/s2protocol.NET)
- [pax.BlazorChartJs](https://github.com/ipax77/pax.BlazorChartJs)
- [December 2019 Reddit retrospective](https://www.reddit.com/r/starcraft/comments/ecjlth/direct_strike_statistics_sc2dsstats/)
