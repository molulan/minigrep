# minigrep
A very basic command-line grep clone written in Rust. This is a project from [The Rust Programming Language](https://doc.rust-lang.org/book/). It follows the minigrep tutorial with a few personal modifications.

## Personal modifications
- Added case-insensitive search flag.
- Refactored search and search_case_insensitive to return an Iterator instead of a vector.

## Usage
```
cargo run -- query_string file_path case_insensitive_flag
```
where `case_insensitive flag` can be either 1 or 0. 
The case insensitivity can also be set via the environment variable `IGNORE_CASE=1`
```
IGNORE_CASE=1 cargo run -- query_string file_path
```
Both can be used at the same time. In that case the `case_insensitive flag` has higher precedence than the environment variable.
