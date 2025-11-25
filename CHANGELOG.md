# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned
- Add unit tests for core functionality
- Implement progress bar for downloads
- Add support for custom category selection
- Implement rate limiting configuration
- Add download statistics and reporting

## [2.0.0] - 2025-11-25

### Added
- Environment variable support via `.env` file
- Configurable `DATA_PATH` for flexible storage locations
- Flexible MongoDB connection supporting both URI and credential-based authentication
- `.env.example` template for easy configuration
- Comprehensive README with badges, detailed documentation, and usage examples
- CONTRIBUTING.md with contribution guidelines
- CHANGELOG.md to track version history
- Support for both `MONGO_URI` and individual MongoDB credentials

### Changed
- **BREAKING**: MongoDB credentials must now be provided via environment variables
- **BREAKING**: Default data path now configurable (was hard-coded)
- Improved error handling in MongoDB connections
- Updated README with modern formatting and comprehensive documentation
- Enhanced project structure for better maintainability
- Updated requirements.txt with `python-dotenv` dependency

### Fixed
- Hard-coded MongoDB credentials removed for security
- Hard-coded paths removed for better portability
- Improved SVG processing error handling
- Better handling of corrupted zip files

### Security
- MongoDB credentials no longer stored in source code
- Added `.env` to `.gitignore` to prevent credential leaks
- Environment-based configuration for sensitive data

## [1.0.0] - 2024-XX-XX

### Added
- Initial release
- Scrapy spider for publicdomainvectors.org
- MongoDB integration for metadata storage
- SVG optimization using scour
- ZIP file extraction and processing
- Category-based file organization
- Duplicate detection and prevention
- User agent rotation
- Support for EPS and SVG formats
- Batch processing of existing zip files
- Error handling for failed downloads

### Features
- Crawl publicdomainvectors.org by date
- Download vector files (SVG, EPS)
- Automatic SVG optimization
- MongoDB metadata storage
- Configurable via scrapy.cfg
- Categories: animals, architecture, backgrounds, business, flags, food-and-drink, nature, objects, people, signs-symbols, transportation

---

## Version History Summary

- **2.0.0** - Open source release with environment-based configuration
- **1.0.0** - Initial private version with basic scraping functionality

## Migration Guide

### Upgrading from 1.x to 2.0

1. **Create `.env` file**:
   ```bash
   cp .env.example .env
   ```

2. **Move your MongoDB credentials** from `settings.py` to `.env`:
   ```env
   MONGO_URI=your_connection_string
   # OR
   MONGO_USERNAME=your_username
   MONGO_PASSWORD=your_password
   MONGO_DATABASE=publicdomainvectors
   ```

3. **Set data path** (optional, defaults to `./data`):
   ```env
   DATA_PATH=/your/custom/path
   ```

4. **Install new dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Remove old hard-coded credentials** from any local modifications

## Links

- [Repository](https://github.com/barisariburnu/python-scrapy-public-domain-vectors)
- [Issues](https://github.com/barisariburnu/python-scrapy-public-domain-vectors/issues)
- [Pull Requests](https://github.com/barisariburnu/python-scrapy-public-domain-vectors/pulls)

---

**Note**: This project follows semantic versioning. For more information, see [semver.org](https://semver.org/).
