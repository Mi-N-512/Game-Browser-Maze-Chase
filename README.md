<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.png">
    <img src="docs/images/banner-light.png" width="820" alt="Browser Maze Chase: Hosts a maze-chase canvas prototype with keyboard handlers, walls, dots and score state.">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-512bd4?logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-6e7681" alt="ASP.NET Core">
</p>

<p align="center">
  <a href="#see-it-in-action">See it in action</a> ·
  <a href="#main-features">Features</a> ·
  <a href="#build-and-run">Build and run</a>
</p>

Hosts a maze-chase canvas prototype with keyboard handlers, walls, dots and score state.

## See it in action

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/maze.png" width="400" alt="The game page: Score, instructions and the board frame. The walls, dots and characters do not draw yet, so the board is empty and the game cannot be played."></td>
    <td align="center" width="50%"><img src="docs/screenshots/home.png" width="400" alt="Home: The start page."></td>
  </tr>
  <tr>
    <td align="center"><b>The game page.</b> Score, instructions and the board frame. The walls, dots and characters do not draw yet, so the board is empty and the game cannot be played.</td>
    <td align="center"><b>Home.</b> The start page.</td>
  </tr>
</table>

<details>
<summary><b>About these pictures</b></summary>

- The pictures come from the real pages, running on a local computer.
- The empty board is a known fault, not a problem with the picture: the drawing code stops with an error on every frame.

</details>

## Main features

Hosts a maze-chase canvas prototype with keyboard handlers, walls, dots and score state.

Gameplay is unfinished: drawing uses undefined this.scale and inconsistent coordinate scaling. The page builds, but playable rendering is not verified.

## Build and run

### Prerequisites and setup

Install a .NET SDK compatible with the target framework listed in the technical notes.  Clone the repository and run commands from its root.

#### Restore dependencies

```powershell
dotnet restore "MazeChase/MazeChase.csproj"
```

Declared dependencies:

Only framework-provided libraries are declared.

#### Build

```powershell
dotnet build "MazeChase/MazeChase.csproj"
```

#### Tests

No automated test project is included. A successful build is not a functional test.

#### Run

```powershell
dotnet run --project "MazeChase/MazeChase.csproj" --no-launch-profile
```

### Good to know

- The Bootstrap and jQuery files these pages link to are not stored in this repository, so a fresh clone looks unstyled. The pictures use the standard copies from the .NET template. To get the same look, run `dotnet new mvc -o ../template` and copy its `wwwroot/lib` folder into the project's `wwwroot`.

<details>
<summary><b>Technical notes</b></summary>

### Technology and architecture

- Language: C#.
- Framework: ASP.NET Core Razor Pages.
- Application type: Web application.
- Target framework(s): net8.0.
- Build system: .NET SDK / MSBuild.

HTTP requests flow through controllers/page handlers and their model/service classes.

Entry points: `MazeChase/Program.cs`.

### Important structure

- `MazeChase.sln`
- `MazeChase/MazeChase.csproj`
- `MazeChase/Pages/`

### Environment and local configuration

No required environment variables are read by the implemented code.

Configuration files: `MazeChase/appsettings.Development.json`, `MazeChase/appsettings.json`. Replace placeholder values locally; use environment variables for secret values. ASP.NET Core maps double underscores in environment variable names to nested configuration keys.

Example (PowerShell):

```powershell
# No secret configuration required for this sample.
```

### Database, datasets and external systems

No external dataset or database is required; sample data is defined in source.

### Verification

Build passed but no meaningful tests exist. Verified on Windows on 2026-09-10 using the declared project files. No automated test suite was present; compilation alone does not prove runtime behavior.

### Security and privacy

Original Git metadata, build output, dependency caches, user settings, deployment profiles and private signing material are excluded. Machine-specific configuration, embedded credentials and personal identifiers were removed or replaced where present. Required source, designer resources, migrations and assets remain in their original relative structure except privacy-safe identifier substitutions and companion-test grouping. Populate local credentials through the configuration described above; never commit real secrets. The ignore rules exclude local secret files. Third-party frontend assets are retained where the pages depend on them and marked as vendored.

</details>
