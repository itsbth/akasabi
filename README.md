# 赤錆（あかさび）

![](misc/demo.gif)

Akasabi (rust) is a command line English/Japanese dictionary. It's heavily inspired by [myougiden](https://github.com/melissaboiko/myougiden) (but only the output format is lifted directly from it).

It works by parsing the EDICT dictionary file, and creating a searchable index with [tantivy](https://github.com/quickwit-oss/tantivy) that allows searching by meaning, reading, or kanji.

## Usage

### Installing

tbd

### Creating the index

To create the index, run `akasabi index`. If no JMdict file exists yet, `JMdict_e.gz` is downloaded from <https://www.edrdg.org/pub/Nihongo/JMdict_e.gz> into akasabi's data directory (e.g. `~/.local/share/akasabi` on Linux) and indexed. Use `--path` to point at an existing `JMdict_e.gz`, `--jmdict-url` to download from a different mirror, and `--index` to choose where the index is stored (it defaults to the data directory too). See [config.toml](config.toml) for the equivalent config file settings.

### Searching

Once the index is created, you can search it with `akasabi search <query>`. The query can be a word, a reading, or a meaning. The search is case-insensitive[^1], and will return all matches that contain the query. You can also specify `--field <field>` to search only a specific field (meaning, reading, or kanji).

[^1]: TODO: Verify that this is actually the case.

## Dependencies

I hope to keep the dependency list short enought that maintaining this list is feasible. Currently, the dependencies are:

- clap: CLI argument parsing
- yansi: ANSI color codes
- tantivy: core search functionality
- env_logger: set log levels by environment variable
- anyhow: error handling
- flate2: decompress gzipped files (jmdict is distributed gzipped)
- itertools: iterator utilities
- reqwest: HTTP client for downloading jmdict
- wana_kana: romaji <-> kana conversion
- xml: XML parsing
- etcetera: get the user data directory (for the default index path)
- lindera: Japanese morphological analysis/tokenization
- tempfile: temporary file creation (used in tests only)

## License

Licensed under either of

- Apache License, Version 2.0
  ([LICENSE-APACHE](LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)
- MIT license
  ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.

In addition, testdata/JMdict_e_test.gz is a small subset of JMdict_e.xml, which is licensed under the [Creative Commons Attribution-ShareAlike Licence (V4.0)](http://www.edrdg.org/edrdg/licence.html).

## Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.
