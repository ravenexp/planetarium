## [0.2.1] - 2026-12-06

### ⚙️ Miscellaneous Tasks

- Fix typos in code comments
- Regenerate cliff.toml config

### 🦊 CI Configuration

- Upgrade GitHub CI workflow
- Switch to crates.io trusted publishing

### 🛠️ Build Configuration

- Upgrade `png` dependency to v0.18
## [0.2.0] - 2023-03-16

### 🚀 Features

- [**breaking**] Use a larger pattern LUT (1024 entries)
- Add zero padding to the pattern LUT

### ⚙️ Miscellaneous Tasks

- Regenerate `cliff.toml` config
## [0.1.6] - 2023-03-13

### 🚀 Features

- Perform subsampling rate factor validation

### 📚 Documentation

- Add `Errors` section to function docstrings

### 🚜 Refactor

- *(png)* Clean up the PNG image export code
- Add `must_use` function attributes
- Use inline string interpolation
- Fix pedantic Clippy nitpicks

### ⚙️ Miscellaneous Tasks

- Silence remaining pedantic Clippy warnings
## [0.1.5] - 2022-04-30

### 🚀 Features

- Implement subsampled gamma RAW image export
- Implement subsampled 8-bit PNG image export
- Implement subsampled 16-bit PNG image export

### 📚 Documentation

- Add a sample image to README.md
- Add subsampled image export examples

### 🧪 Testing

- Refactor canvas image export unit tests
- Add raw image export integration tests
- Add PNG image export integration tests

### 🦊 CI Configuration

- Update and simplify GitLab CI config
- Add `rust.yml` workflow
- Add `publish.yml` workflow
## [0.1.4] - 2022-03-03

### 🚀 Features

- Add subsampled canvas image export method

### 🐛 Bug Fixes

- *(ci)* Update the documentation publish job
## [0.1.3] - 2021-12-17

### 🚀 Features

- Add a public rectangle struct named `Window`
- Add `window_spans()` method for windowed access
- Add the window image export method

### 📚 Documentation

- Add window image export examples

### 🚜 Refactor

- Move image export code into a submodule

### 🦊 CI Configuration

- Fail the clippy check on warnings
## [0.1.2] - 2021-11-23

### 🚀 Features

- Improve `SpotShape` type ergonomics
- Define `From<T>` conversions for `SpotShape`
- Implement the view coordinate transformation
- Improve `Transform` type ergonomics
- Define `From<T>` conversions for `Transform`

### 📚 Documentation

- Add a `Canvas` struct doctest

### 🦊 CI Configuration

- Add clippy checks with `--no-default-features`
## [0.1.1] - 2021-11-16

### 🚀 Features

- Add methods for spot parameters evaluation
- Implement export to RAW image formats

### 📚 Documentation

- Add spot parameters adjustment doctests
- Update README.md

### 🚜 Refactor

- Extract the pattern LUT into its own type
- Simplify the inner render loop

### ⚙️ Miscellaneous Tasks

- Add `git-cliff` config file
- Add a change log file

### 🦊 CI Configuration

- Add a basic GitLab CI config file
## [0.1.0] - 2021-11-08

### 🚀 Features

- Initial commit
- Implement the minimal public API
- Implement basic spot image drawing
- Implement light spot image rasterization kernel
- Implement Airy disc pattern LUT initialization
- Implement exact light spot shape transformation
- Add canvas background and brightness adjustment
- Add spot position and illumination adjustments
- Add initial PNG image export support
- Use `png::Encoder` to make 16-bit linear PNG images
- Add sRGB gamma compression curve module
- Implement 8-bit gamma-compressed grayscale PNG export

### 🐛 Bug Fixes

- Adjust effective spot radius estimation
- Rewrite spot image bounding box calculation

### 📚 Documentation

- Add a doctest for the main crate module
- Add PNG image export doctests
- Add some example code to README

### ⚙️ Miscellaneous Tasks

- Improve `SpotShape` type ergonomics
