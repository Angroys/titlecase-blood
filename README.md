# titlecase-blood: a port of the Python library titlecase in Blood

titlecase-blood is an independent port of part of the Python library [titlecase](https://github.com/ppannuto/python-titlecase) 2.4.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: headlines in title case. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`titlecase` with `small_first_last` and `preserve_blank_lines`

**Limits:** ASCII text only. No callback and no own list of small words. Compared with the `regex` package installed, which the original uses if it is there.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/titlecase-blood.git
cd titlecase-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("titlecase")
```

## Tests

3 tests in Blood, and 8070 cases with the same result as the original. The port refused 279 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 100 headlines, one call each | 9.77 | 0.289 | 34 times faster |
| The same as one text | 10.7 | 0.0797 | 135 times faster |
| One word | 0.026 | 0.00229 | 11 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can titlecase-blood replace the Python library titlecase?

Only for the part it covers: `titlecase` with `small_first_last` and `preserve_blank_lines`. ASCII text only. No callback and no own list of small words. Compared with the `regex` package installed, which the original uses if it is there. For input it does not cover it stops with an error. You build it yourself, and importing titlecase still loads the original.

### Is titlecase-blood faster than titlecase?

In the main task (100 headlines, one call each) this project measured 9.77 ms for the original and 0.289 ms for the Blood version, which is 34 times faster. No measured task was slower.

### Does titlecase-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
