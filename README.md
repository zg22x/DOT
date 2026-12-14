# Dot — A Modern Programming Language

<p align="center">
  <strong>A small language with room to build.</strong><br/>
  Write scripts, create desktop interfaces, build games, and explore numerical computing with Dot.
</p>

<p align="center">
  <a href="https://github.com/zg22x/DOT"><img src="https://img.shields.io/badge/project-Dot-161b22?style=for-the-badge" alt="Dot project"/></a>
  <a href="https://github.com/zg22x/DOT/stargazers"><img src="https://img.shields.io/github/stars/zg22x/DOT?style=for-the-badge&color=e3b341" alt="GitHub stars"/></a>
  <a href="https://github.com/zg22x/DOT/issues"><img src="https://img.shields.io/github/issues/zg22x/DOT?style=for-the-badge" alt="GitHub issues"/></a>
  <a href="https://github.com/zg22x/DOT/releases"><img src="https://img.shields.io/github/v/release/zg22x/DOT?display_name=tag&style=for-the-badge" alt="Latest release"/></a>
</p>

<p align="center">
  <a href="#about-dot">About</a> ·
  <a href="#language-highlights">Features</a> ·
  <a href="#quick-look">Quick look</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#project-website">Website</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

## About Dot

**Dot** is a general-purpose programming language project focused on approachable syntax and practical capabilities. Its ecosystem includes a language runtime, built-in modules, a native UI toolkit, and Dot Studio — a desktop coding environment.

The language is designed to be useful across different kinds of projects:

- Small scripts and command-line utilities
- Desktop applications and graphical interfaces
- 2D games and interactive experiments
- Mathematical and numerical computing
- Reusable modules and developer tools

This repository contains the **Dot project website and its presentation/documentation experience**. The website introduces the language, showcases examples, and provides an entry point to its documentation and downloads. It is not the language runtime source repository.

## Language Highlights

### Expressive, familiar syntax

Dot includes variables, functions, closures, classes, lists, tables, loops, conditionals, and exception handling.

```dot
fn greet(name) {
    say f"Hello, {name}!"
}

let language = "Dot"
greet(language)
```

### Built-in modules

The documented standard modules include:

| Module | Purpose |
| --- | --- |
| `math` | Mathematical functions and constants |
| `fs` | File and directory operations |
| `sys` | Runtime, environment, process and script information |
| `json` | Parse, serialize, load and save JSON |
| `time` | Time and date utilities |
| `gc` | Garbage collector controls and statistics |
| `ui` | Native graphical user interfaces |
| `stats` | Statistical and numerical utilities |
| `solve` | Numerical solving, integration and differentiation |
| `matrix` | Matrix and vector operations |

### Desktop UI and interactive projects

Dot's UI module makes it possible to create native desktop interfaces using Dot code. The project examples also demonstrate interactive programs and games controlled with the keyboard.

### Runtime and developer workflow

The Dot documentation describes a bytecode-based execution environment, automatic memory management, a REPL, command-line execution, and debugging helpers such as `dbg`, `assert`, and `inspect`.

> Features and platform support are evolving. Check the documentation and release notes for the capabilities available in your installed version.

## Quick Look

A small example showing variables, functions, and formatted strings:

```dot
fn rectangle_area(width, height) {
    return width * height
}

let width = 12
let height = 8
let area = rectangle_area(width, height)

say f"Area: {area}"
```

Run a Dot source file with the Dot command-line tool:

```bash
dot run path/to/program.dot
```

Start an interactive session:

```bash
dot repl
```

The exact installation and setup steps depend on the published build. See the project's releases and documentation before installing.

## Project Website

The website is the public-facing home for the Dot project. It is intended to provide:

- An introduction to the language and its goals
- A visual showcase of Dot examples and projects
- Language documentation and API references
- Download access for available builds
- A bilingual experience for English and Arabic readers

### Screenshots

<p align="center">
  <strong>Home</strong><br/>
  <img src="screenshot/screenshot.png" alt="Dot website home page" width="90%"/>
</p>

<p align="center">
  <strong>Project showcase</strong><br/>
  <img src="screenshot/screenshot1.png" alt="Dot project showcase" width="90%"/>
</p>

<p align="center">
  <strong>Documentation</strong><br/>
  <img src="screenshot/screenshot2.png" alt="Dot documentation page" width="90%"/>
</p>

## Documentation

Start with the language reference and module guides:

- [Language Reference](docs/README.md)
- [UI API](docs/UI.md)
- [Math and Numerical Computing](docs/MATH.md)
- [Tasks and Timers](docs/TASKS.md)
- [Terminal and REPL](docs/TERMINAL.md)

If a link does not match the current repository layout, browse the repository's documentation folder or the documentation section of the project website.

## Technology

The website is built with a modern frontend toolchain:

- **React** and **TypeScript** for the application interface
- **Vite** for development and production builds
- **Tailwind CSS** for styling
- **Motion** for interface animation
- **Lucide** for icons

The Dot language runtime and its native components are separate from the website's frontend stack.

## Roadmap

The broader Dot ecosystem is being developed incrementally. Areas of ongoing interest include:

- Clearer language and standard-library documentation
- More examples and practical learning projects
- Better editor assistance and diagnostics
- A package workflow for sharing reusable Dot libraries
- A community package registry
- Continued improvements to the native UI experience

Roadmap items are goals, not promises of features already released.

## Contributing

Contributions, bug reports, documentation improvements, and thoughtful suggestions are welcome.

1. Open an issue describing the problem or proposal.
2. For code changes, fork the repository and create a focused branch.
3. Keep pull requests small and explain what changed and how it was checked.
4. Include screenshots for visible website changes when useful.

Please be respectful and constructive when participating in discussions.

## Feedback and Support

- **Issues:** [Report a bug or request an improvement](https://github.com/zg22x/DOT/issues)
- **Discussions:** Use the repository's available discussion space for questions and ideas.
- **Email:** [zakriaazzouz02@gmail.com](mailto:zakriaazzouz02@gmail.com)
- **GitHub:** [@zg22x](https://github.com/zg22x)

## License

Check the repository for a `LICENSE` file and its terms before redistributing or reusing this project.

---

<p align="center">
  <strong>Dot</strong><br/>
  Built to make programming feel direct, practical, and creative.
</p>
