# Go Learning

A hands-on collection of Go programs that re-create the examples from [Go by Example](https://gobyexample.com/).

This repository is a personal learning project: each example is typed out, run, and understood one at a time. Together they cover the core of the Go language — from syntax basics all the way to concurrency, the standard library, and command-line programs.

## Prerequisites

- [Go](https://go.dev/dl/) 1.22 or later (developed with Go 1.27)

## How to Run

Every example lives in the `main/` directory as a standalone program. Run any one of them directly:

```sh
go run main/1_hello_world.go
go run main/28_goroutines.go
go run main/80_tcp_server.go
```

> Note: each file is a complete `package main` with its own `func main()`. They are meant to be run individually (as above), not built together as a single binary.

## Topics Covered

### Basics
| # | Example | File |
|---|---------|------|
| 01 | Hello World | [main/1_hello_world.go](main/1_hello_world.go) |
| 02 | Values | [main/2_values.go](main/2_values.go) |
| 03 | Variables | [main/3_variables.go](main/3_variables.go) |
| 04 | Constants | [main/4_constants.go](main/4_constants.go) |
| 05 | For | [main/5_for.go](main/5_for.go) |
| 06 | If/Else | [main/6_if_else.go](main/6_if_else.go) |
| 07 | Switch | [main/7_switch.go](main/7_switch.go) |
| 08 | Arrays | [main/8_arrays.go](main/8_arrays.go) |
| 09 | Slices | [main/9_slices.go](main/9_slices.go) |
| 10 | Maps | [main/10_maps.go](main/10_maps.go) |

### Functions & Structs
| # | Example | File |
|---|---------|------|
| 11 | Functions | [main/11_functions.go](main/11_functions.go) |
| 12 | Multiple Return Values | [main/12_multiple_return_values.go](main/12_multiple_return_values.go) |
| 13 | Variadic Functions | [main/13_variadic_functions.go](main/13_variadic_functions.go) |
| 14 | Closures | [main/14_closures.go](main/14_closures.go) |
| 15 | Recursion | [main/15_recursion.go](main/15_recursion.go) |
| 16 | Range over Built-in Types | [main/16_range_over_built-in_types.go](main/16_range_over_built-in_types.go) |
| 17 | Pointers | [main/17_pointers.go](main/17_pointers.go) |
| 18 | Strings and Runes | [main/18_strings_and_runes.go](main/18_strings_and_runes.go) |
| 19 | Structs | [main/19_structs.go](main/19_structs.go) |
| 20 | Methods | [main/20_methods.go](main/20_methods.go) |
| 21 | Interfaces | [main/21_interfaces.go](main/21_interfaces.go) |
| 22 | Enums | [main/22_enums.go](main/22_enums.go) |
| 23 | Struct Embedding | [main/23_struct_embedding.go](main/23_struct_embedding.go) |
| 24 | Generics | [main/24_generics.go](main/24_generics.go) |
| 25 | Range over Iterators | [main/25_range_over_iterators.go](main/25_range_over_iterators.go) |

### Errors
| # | Example | File |
|---|---------|------|
| 26 | Errors | [main/26_errors.go](main/26_errors.go) |
| 27 | Custom Errors | [main/27_custom_errors.go](main/27_custom_errors.go) |

### Concurrency
| # | Example | File |
|---|---------|------|
| 28 | Goroutines | [main/28_goroutines.go](main/28_goroutines.go) |
| 29 | Channels | [main/29_channels.go](main/29_channels.go) |
| 30 | Channel Buffering | [main/30_channel_buffering.go](main/30_channel_buffering.go) |
| 31 | Channel Synchronization | [main/31_channel_synchronization.go](main/31_channel_synchronization.go) |
| 32 | Channel Directions | [main/32_channel_directions.go](main/32_channel_directions.go) |
| 33 | Select | [main/33_select.go](main/33_select.go) |
| 34 | Timeouts | [main/34_timeouts.go](main/34_timeouts.go) |
| 35 | Non-Blocking Channel Operations | [main/35_non-blocking_channel_operations.go](main/35_non-blocking_channel_operations.go) |
| 36 | Closing Channels | [main/36_closing_channels.go](main/36_closing_channels.go) |
| 37 | Range over Channels | [main/37_range_over_channels.go](main/37_range_over_channels.go) |
| 38 | Timers | [main/38_timers.go](main/38_timers.go) |
| 39 | Tickers | [main/39_tickers.go](main/39_tickers.go) |
| 40 | Worker Pools | [main/40_worker_pools.go](main/40_worker_pools.go) |
| 41 | WaitGroups | [main/41_waitGroups.go](main/41_waitGroups.go) |
| 42 | Rate Limiting | [main/42_rate_limiting.go](main/42_rate_limiting.go) |
| 43 | Atomic Counters | [main/43_atomic_counters.go](main/43_atomic_counters.go) |
| 44 | Mutexes | [main/44_mutexes.go](main/44_mutexes.go) |
| 45 | Stateful Goroutines | [main/45_stateful_goroutines.go](main/45_stateful_goroutines.go) |

### Standard Library
| # | Example | File |
|---|---------|------|
| 46 | Sorting | [main/46_sorting.go](main/46_sorting.go) |
| 47 | Sorting by Functions | [main/47_sorting_by_functions.go](main/47_sorting_by_functions.go) |
| 48 | Panic | [main/48_panic.go](main/48_panic.go) |
| 49 | Defer | [main/49_defer.go](main/49_defer.go) |
| 50 | Recover | [main/50_recover.go](main/50_recover.go) |
| 51 | String Functions | [main/51_string_functions.go](main/51_string_functions.go) |
| 52 | String Formatting | [main/52_string_formatting.go](main/52_string_formatting.go) |
| 53 | Text Templates | [main/53_text_templates.go](main/53_text_templates.go) |
| 54 | Regular Expressions | [main/54_regular_expressions.go](main/54_regular_expressions.go) |
| 55 | JSON | [main/55_json.go](main/55_json.go) |
| 56 | XML | [main/56_xml.go](main/56_xml.go) |
| 57 | Time | [main/57_time.go](main/57_time.go) |
| 58 | Epoch | [main/58_epoch.go](main/58_epoch.go) |
| 59 | Time Formatting / Parsing | [main/59_time_formatting_or_parsing.go](main/59_time_formatting_or_parsing.go) |
| 60 | Random Numbers | [main/60_random_numbers.go](main/60_random_numbers.go) |
| 61 | Number Parsing | [main/61_number_parsing.go](main/61_number_parsing.go) |
| 62 | URL Parsing | [main/62_url_parsing.go](main/62_url_parsing.go) |
| 63 | SHA256 Hashes | [main/63_sha256_hashes.go](main/63_sha256_hashes.go) |
| 64 | Base64 Encoding | [main/64_base64_encoding.go](main/64_base64_encoding.go) |

### File I/O & Filesystem
| # | Example | File |
|---|---------|------|
| 65 | Reading Files | [main/65_reading_files.go](main/65_reading_files.go) |
| 66 | Writing Files | [main/66_writing_files.go](main/66_writing_files.go) |
| 67 | Line Filters | [main/67_line_filters.go](main/67_line_filters.go) |
| 68 | File Paths | [main/68_file_paths.go](main/68_file_paths.go) |
| 69 | Directories | [main/69_directories.go](main/69_directories.go) |
| 70 | Temporary Files and Directories | [main/70_temporary_files_and_directories.go](main/70_temporary_files_and_directories.go) |
| 71 | Embed Directive | [main/71_embed_directive.go](main/71_embed_directive.go) |

### Testing
| # | Example | File |
|---|---------|------|
| 72 | Testing and Benchmarking | [main/72_testing_and_benchmarking.go](main/72_testing_and_benchmarking.go) |

### Command Line
| # | Example | File |
|---|---------|------|
| 73 | Command-Line Arguments | [main/73_command-line_arguments.go](main/73_command-line_arguments.go) |
| 74 | Command-Line Flags | [main/74_command-line_flags.go](main/74_command-line_flags.go) |
| 75 | Command-Line Subcommands | [main/75_command-line_subcommands.go](main/75_command-line_subcommands.go) |
| 76 | Environment Variables | [main/76_environment_variables.go](main/76_environment_variables.go) |
| 77 | Logging | [main/77_logging.go](main/77_logging.go) |

### Networking
| # | Example | File |
|---|---------|------|
| 78 | HTTP Client | [main/78_http_client.go](main/78_http_client.go) |
| 79 | HTTP Server | [main/79_http_server.go](main/79_http_server.go) |
| 80 | TCP Server | [main/80_tcp_server.go](main/80_tcp_server.go) |
| 81 | Context | [main/81_context.go](main/81_context.go) |

### Processes & Signals
| # | Example | File |
|---|---------|------|
| 82 | Spawning Processes | [main/82_spawning_processes.go](main/82_spawning_processes.go) |
| 83 | Exec'ing Processes | [main/83_execing_processes.go](main/83_execing_processes.go) |
| 84 | Signals | [main/84_signals.go](main/84_signals.go) |
| 85 | Exit | [main/85_exit.go](main/85_exit.go) |

## Progress

All 85 examples from Go by Example have been re-created. ✅

## Reference

- [Go by Example](https://gobyexample.com/) — the original tutorial this project follows
- [Go Documentation](https://go.dev/doc/) — official Go docs
