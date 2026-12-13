# Mutation score (ANSI decoding)

Measured locally on 2026-12-13 UTC at [3c4ad8c3e5a15f6a7320566101e6b59e251e8dab](https://github.com/yungSNAT/ApollinaireASCII/commit/3c4ad8c3e5a15f6a7320566101e6b59e251e8dab) · [src/ansi.rs](https://github.com/yungSNAT/ApollinaireASCII/blob/3c4ad8c3e5a15f6a7320566101e6b59e251e8dab/src/ansi.rs).

**89.1%** from 148 caught, 16 missed and 2 timed out. Excluded for compilation errors in the mutated source · 7.

Selected tests passed in both the clean run and the baseline · 12.

| Mutation | Outcome |
| --- | --- |
| `src/ansi.rs:33:5: replace is_ansi_name -> bool with true` | CaughtMutant |
| `src/ansi.rs:33:5: replace is_ansi_name -> bool with false` | CaughtMutant |
| `src/ansi.rs:37:5: replace extension -> Option<String> with None` | CaughtMutant |
| `src/ansi.rs:37:5: replace extension -> Option<String> with Some(String::new())` | CaughtMutant |
| `src/ansi.rs:37:5: replace extension -> Option<String> with Some("xyzzy".into())` | CaughtMutant |
| `src/ansi.rs:83:5: replace read -> Result<Frame> with Ok(Default::default())` | Unviable |
| `src/ansi.rs:84:9: delete match arm Some("xb") in read` | MissedMutant |
| `src/ansi.rs:85:9: delete match arm Some("adf") in read` | MissedMutant |
| `src/ansi.rs:86:9: delete match arm Some("idf") in read` | MissedMutant |
| `src/ansi.rs:87:9: delete match arm Some("tnd") in read` | MissedMutant |
| `src/ansi.rs:88:14: replace match guard !name.to_ascii_lowercase().ends_with(".utf8.ans") with true in read` | CaughtMutant |
| `src/ansi.rs:88:14: replace match guard !name.to_ascii_lowercase().ends_with(".utf8.ans") with false in read` | CaughtMutant |
| `src/ansi.rs:88:14: delete ! in read` | CaughtMutant |
| `src/ansi.rs:92:49: replace == with != in read` | CaughtMutant |
| `src/ansi.rs:99:68: replace == with != in read` | CaughtMutant |
| `src/ansi.rs:100:18: replace + with - in read` | CaughtMutant |
| `src/ansi.rs:100:18: replace + with * in read` | CaughtMutant |
| `src/ansi.rs:101:72: replace == with != in read` | CaughtMutant |
| `src/ansi.rs:102:32: replace == with != in read` | CaughtMutant |
| `src/ansi.rs:102:63: replace + with - in read` | CaughtMutant |
| `src/ansi.rs:102:63: replace + with * in read` | CaughtMutant |
| `src/ansi.rs:119:5: replace read_bin -> Result<Frame> with Ok(Default::default())` | Unviable |
| `src/ansi.rs:144:9: replace Sauce::split -> (&[u8], Option<Self>) with (Vec::leak(Vec::new()), None)` | CaughtMutant |
| `src/ansi.rs:144:9: replace Sauce::split -> (&[u8], Option<Self>) with (Vec::leak(Vec::new()), Some(Default::default()))` | Unviable |
| `src/ansi.rs:144:9: replace Sauce::split -> (&[u8], Option<Self>) with (Vec::leak(vec![0]), None)` | CaughtMutant |
| `src/ansi.rs:144:9: replace Sauce::split -> (&[u8], Option<Self>) with (Vec::leak(vec![0]), Some(Default::default()))` | Unviable |
| `src/ansi.rs:144:9: replace Sauce::split -> (&[u8], Option<Self>) with (Vec::leak(vec![1]), None)` | CaughtMutant |
| `src/ansi.rs:144:9: replace Sauce::split -> (&[u8], Option<Self>) with (Vec::leak(vec![1]), Some(Default::default()))` | Unviable |
| `src/ansi.rs:148:12: delete ! in Sauce::split` | CaughtMutant |
| `src/ansi.rs:151:25: replace + with - in Sauce::split` | CaughtMutant |
| `src/ansi.rs:151:25: replace + with * in Sauce::split` | MissedMutant |
| `src/ansi.rs:151:30: replace * with + in Sauce::split` | MissedMutant |
| `src/ansi.rs:151:30: replace * with / in Sauce::split` | CaughtMutant |
| `src/ansi.rs:153:25: replace match guard record[104] > 0 && bytes[at..].starts_with(b"COMNT") with true in Sauce::split` | CaughtMutant |
| `src/ansi.rs:153:25: replace match guard record[104] > 0 && bytes[at..].starts_with(b"COMNT") with false in Sauce::split` | MissedMutant |
| `src/ansi.rs:153:41: replace && with \|\| in Sauce::split` | MissedMutant |
| `src/ansi.rs:153:37: replace > with == in Sauce::split` | MissedMutant |
| `src/ansi.rs:153:37: replace > with < in Sauce::split` | MissedMutant |
| `src/ansi.rs:153:37: replace > with >= in Sauce::split` | MissedMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(Vec::new()), None)` | CaughtMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(Vec::new()), Some(0))` | CaughtMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(Vec::new()), Some(1))` | CaughtMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(vec![0]), None)` | CaughtMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(vec![0]), Some(0))` | CaughtMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(vec![0]), Some(1))` | CaughtMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(vec![1]), None)` | CaughtMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(vec![1]), Some(0))` | CaughtMutant |
| `src/ansi.rs:170:5: replace sauce -> (&[u8], Option<usize>) with (Vec::leak(vec![1]), Some(1))` | CaughtMutant |
| `src/ansi.rs:173:58: replace && with \|\| in sauce` | CaughtMutant |
| `src/ansi.rs:173:38: replace && with \|\| in sauce` | CaughtMutant |
| `src/ansi.rs:173:33: replace == with != in sauce` | CaughtMutant |
| `src/ansi.rs:173:53: replace <= with > in sauce` | CaughtMutant |
| `src/ansi.rs:173:69: replace > with == in sauce` | CaughtMutant |
| `src/ansi.rs:173:69: replace > with < in sauce` | CaughtMutant |
| `src/ansi.rs:173:69: replace > with >= in sauce` | CaughtMutant |
| `src/ansi.rs:193:5: replace decode -> Result<Frame> with Ok(Default::default())` | Unviable |
| `src/ansi.rs:195:43: replace == with != in decode` | CaughtMutant |
| `src/ansi.rs:203:5: replace render -> Result<Frame> with Ok(Default::default())` | Unviable |
| `src/ansi.rs:203:38: replace > with == in render` | CaughtMutant |
| `src/ansi.rs:203:38: replace > with < in render` | CaughtMutant |
| `src/ansi.rs:203:38: replace > with >= in render` | MissedMutant |
| `src/ansi.rs:209:43: replace \|\| with && in render` | CaughtMutant |
| `src/ansi.rs:209:24: replace == with != in render` | CaughtMutant |
| `src/ansi.rs:209:77: replace == with != in render` | CaughtMutant |
| `src/ansi.rs:212:36: replace && with \|\| in render` | CaughtMutant |
| `src/ansi.rs:212:17: replace == with != in render` | CaughtMutant |
| `src/ansi.rs:228:14: replace > with == in render` | CaughtMutant |
| `src/ansi.rs:228:14: replace > with < in render` | CaughtMutant |
| `src/ansi.rs:228:14: replace > with >= in render` | MissedMutant |
| `src/ansi.rs:231:19: replace > with == in render` | CaughtMutant |
| `src/ansi.rs:231:19: replace > with < in render` | CaughtMutant |
| `src/ansi.rs:231:19: replace > with >= in render` | CaughtMutant |
| `src/ansi.rs:237:42: replace - with + in render` | CaughtMutant |
| `src/ansi.rs:237:42: replace - with / in render` | CaughtMutant |
| `src/ansi.rs:237:34: replace + with - in render` | CaughtMutant |
| `src/ansi.rs:237:34: replace + with * in render` | CaughtMutant |
| `src/ansi.rs:244:5: replace lines -> Vec<Vec<u8>> with vec![]` | CaughtMutant |
| `src/ansi.rs:244:5: replace lines -> Vec<Vec<u8>> with vec![vec![]]` | CaughtMutant |
| `src/ansi.rs:244:5: replace lines -> Vec<Vec<u8>> with vec![vec![0]]` | CaughtMutant |
| `src/ansi.rs:244:5: replace lines -> Vec<Vec<u8>> with vec![vec![1]]` | CaughtMutant |
| `src/ansi.rs:245:23: replace == with != in lines` | CaughtMutant |
| `src/ansi.rs:248:53: replace != with == in lines` | CaughtMutant |
| `src/ansi.rs:249:25: replace == with != in lines` | CaughtMutant |
| `src/ansi.rs:250:52: replace * with + in lines` | CaughtMutant |
| `src/ansi.rs:250:52: replace * with / in lines` | CaughtMutant |
| `src/ansi.rs:250:47: replace + with - in lines` | CaughtMutant |
| `src/ansi.rs:250:47: replace + with * in lines` | CaughtMutant |
| `src/ansi.rs:250:43: replace / with % in lines` | CaughtMutant |
| `src/ansi.rs:250:43: replace / with * in lines` | CaughtMutant |
| `src/ansi.rs:259:23: replace && with \|\| in lines` | CaughtMutant |
| `src/ansi.rs:259:19: replace > with == in lines` | CaughtMutant |
| `src/ansi.rs:259:19: replace > with < in lines` | CaughtMutant |
| `src/ansi.rs:259:19: replace > with >= in lines` | MissedMutant |
| `src/ansi.rs:268:5: replace screen -> Result<(Vec<Vec<u8>>, usize)> with Ok((vec![], 0))` | CaughtMutant |
| `src/ansi.rs:268:5: replace screen -> Result<(Vec<Vec<u8>>, usize)> with Ok((vec![], 1))` | CaughtMutant |
| `src/ansi.rs:268:5: replace screen -> Result<(Vec<Vec<u8>>, usize)> with Ok((vec![vec![]], 0))` | CaughtMutant |
| `src/ansi.rs:268:5: replace screen -> Result<(Vec<Vec<u8>>, usize)> with Ok((vec![vec![]], 1))` | CaughtMutant |
| `src/ansi.rs:268:5: replace screen -> Result<(Vec<Vec<u8>>, usize)> with Ok((vec![vec![0]], 0))` | CaughtMutant |
| `src/ansi.rs:268:5: replace screen -> Result<(Vec<Vec<u8>>, usize)> with Ok((vec![vec![0]], 1))` | CaughtMutant |
| `src/ansi.rs:268:5: replace screen -> Result<(Vec<Vec<u8>>, usize)> with Ok((vec![vec![1]], 0))` | CaughtMutant |
| `src/ansi.rs:268:5: replace screen -> Result<(Vec<Vec<u8>>, usize)> with Ok((vec![vec![1]], 1))` | CaughtMutant |
| `src/ansi.rs:277:15: replace += with -= in screen` | CaughtMutant |
| `src/ansi.rs:277:15: replace += with *= in screen` | Timeout |
| `src/ansi.rs:278:23: replace && with \|\| in screen` | CaughtMutant |
| `src/ansi.rs:278:14: replace >= with < in screen` | CaughtMutant |
| `src/ansi.rs:278:31: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:285:13: delete match arm b'\r' in screen` | CaughtMutant |
| `src/ansi.rs:286:13: delete match arm b'\n' in screen` | CaughtMutant |
| `src/ansi.rs:288:13: delete match arm b'\t' in screen` | CaughtMutant |
| `src/ansi.rs:353:13: delete match arm 0x1b in screen` | CaughtMutant |
| `src/ansi.rs:284:22: replace match guard wrap == Wrap::NextGlyph with true in screen` | CaughtMutant |
| `src/ansi.rs:284:22: replace match guard wrap == Wrap::NextGlyph with false in screen` | CaughtMutant |
| `src/ansi.rs:287:22: replace match guard !pending with true in screen` | MissedMutant |
| `src/ansi.rs:287:22: replace match guard !pending with false in screen` | CaughtMutant |
| `src/ansi.rs:289:21: replace match guard art.get(index) == Some(&b'[') with true in screen` | CaughtMutant |
| `src/ansi.rs:289:21: replace match guard art.get(index) == Some(&b'[') with false in screen` | CaughtMutant |
| `src/ansi.rs:284:27: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:287:22: delete ! in screen` | CaughtMutant |
| `src/ansi.rs:287:51: replace * with + in screen` | CaughtMutant |
| `src/ansi.rs:287:51: replace * with / in screen` | CaughtMutant |
| `src/ansi.rs:287:46: replace + with - in screen` | CaughtMutant |
| `src/ansi.rs:287:46: replace + with * in screen` | CaughtMutant |
| `src/ansi.rs:287:42: replace / with % in screen` | CaughtMutant |
| `src/ansi.rs:287:42: replace / with * in screen` | CaughtMutant |
| `src/ansi.rs:289:36: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:290:40: replace + with - in screen` | CaughtMutant |
| `src/ansi.rs:290:40: replace + with * in screen` | CaughtMutant |
| `src/ansi.rs:293:27: replace += with -= in screen` | CaughtMutant |
| `src/ansi.rs:293:27: replace += with *= in screen` | Timeout |
| `src/ansi.rs:298:20: delete ! in screen` | CaughtMutant |
| `src/ansi.rs:304:23: replace += with -= in screen` | CaughtMutant |
| `src/ansi.rs:304:23: replace += with *= in screen` | CaughtMutant |
| `src/ansi.rs:305:57: replace - with + in screen` | CaughtMutant |
| `src/ansi.rs:305:57: replace - with / in screen` | MissedMutant |
| `src/ansi.rs:305:75: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:309:79: replace - with + in screen` | CaughtMutant |
| `src/ansi.rs:309:79: replace - with / in screen` | CaughtMutant |
| `src/ansi.rs:312:25: replace &= with \|= in screen` | CaughtMutant |
| `src/ansi.rs:312:28: delete ! in screen` | CaughtMutant |
| `src/ansi.rs:316:21: delete match arm 0 in screen` | CaughtMutant |
| `src/ansi.rs:317:21: delete match arm 1 in screen` | CaughtMutant |
| `src/ansi.rs:318:21: delete match arm 2 in screen` | CaughtMutant |
| `src/ansi.rs:322:21: delete match arm b'A' in screen` | CaughtMutant |
| `src/ansi.rs:323:21: delete match arm b'B' in screen` | CaughtMutant |
| `src/ansi.rs:324:21: delete match arm b'C' in screen` | CaughtMutant |
| `src/ansi.rs:325:21: delete match arm b'D' in screen` | CaughtMutant |
| `src/ansi.rs:326:21: delete match arm b'H' \| b'f' in screen` | CaughtMutant |
| `src/ansi.rs:335:21: delete match arm b'J' \| b'K' in screen` | CaughtMutant |
| `src/ansi.rs:347:21: delete match arm b's' in screen` | CaughtMutant |
| `src/ansi.rs:348:21: delete match arm b'u' in screen` | CaughtMutant |
| `src/ansi.rs:331:29: replace match guard first == 2 with true in screen` | CaughtMutant |
| `src/ansi.rs:331:29: replace match guard first == 2 with false in screen` | CaughtMutant |
| `src/ansi.rs:328:35: replace - with + in screen` | CaughtMutant |
| `src/ansi.rs:328:35: replace - with / in screen` | CaughtMutant |
| `src/ansi.rs:329:64: replace - with + in screen` | CaughtMutant |
| `src/ansi.rs:329:64: replace - with / in screen` | CaughtMutant |
| `src/ansi.rs:331:35: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:337:48: replace && with \|\| in screen` | CaughtMutant |
| `src/ansi.rs:337:40: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:337:57: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:339:47: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:355:31: replace \|\| with && in screen` | CaughtMutant |
| `src/ansi.rs:355:22: replace >= with < in screen` | CaughtMutant |
| `src/ansi.rs:358:22: replace >= with < in screen` | CaughtMutant |
| `src/ansi.rs:361:31: replace <= with > in screen` | CaughtMutant |
| `src/ansi.rs:362:40: replace + with - in screen` | CaughtMutant |
| `src/ansi.rs:362:40: replace + with * in screen` | CaughtMutant |
| `src/ansi.rs:365:19: replace += with -= in screen` | CaughtMutant |
| `src/ansi.rs:365:19: replace += with *= in screen` | CaughtMutant |
| `src/ansi.rs:367:51: replace && with \|\| in screen` | CaughtMutant |
| `src/ansi.rs:367:32: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:367:56: replace == with != in screen` | CaughtMutant |
| `src/ansi.rs:371:17: replace == with != in screen` | CaughtMutant |

Rust mutation score v1 uses 100 × caught / (caught + missed + timed out), rounded down to one decimal place. No viable mutants gives N/A. Only the named production file is in scope. No extra exclusions.

## Reproduce the measurement

Use a disposable checkout of the measured commit on Linux x86-64 with Rust 1.99.1 and cargo-mutants 27.1.0. The run used default features and offline dependencies. The command temporarily changes the selected source file.

~~~sh
export CARGO_PROFILE_TEST_DEBUG=0 CARGO_TERM_COLOR=never RUST_TEST_THREADS=1
cargo test --locked -p apollinaire-ascii --test=ansi
cargo mutants --no-config --no-shuffle --package apollinaire-ascii --file src/ansi.rs --cargo-arg=--locked --cargo-arg=--test=ansi --in-place --timeout 90
~~~

## Updates

This is the last verified result for the scope above. To refresh it, run the manual mutation workflow on the default branch, check the evidence and submit the report and badge together for review. A failed run leaves the last verified result in place.
