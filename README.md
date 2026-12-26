# hsluv-blood: a port of the Python library hsluv in Blood

hsluv-blood is an independent port of part of the Python library [hsluv](https://github.com/hsluv/hsluv-python) 5.0.5 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: colours with even lightness. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/graphics.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

Conversions between RGB, hexadecimal, LCh, HSLuv and HPLuv

**Limits:** The steps through XYZ and Luv are not offered. Results are compared with a tolerance of 1e-13. An input whose result is not a finite number is refused. `rgb_to_hsluv_many` converts a whole array in one call, which the original does not have.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/hsluv-blood.git
cd hsluv-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("hsluv")
```

## Tests

3 tests in Blood, and 2916 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Convert 500 colours to HSLuv, one call each | 5 | 1.29 | 3.9 times faster |
| Convert 500 HSLuv colours to hexadecimal | 7.02 | 2.44 | 2.9 times faster |
| Read 500 hexadecimal colours | 0.407 | 0.682 | 1.7 times slower |
| Convert 500 colours, in one call with Blood | 5.18 | 0.126 | 41 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can hsluv-blood replace the Python library hsluv?

Only for the part it covers: Conversions between RGB, hexadecimal, LCh, HSLuv and HPLuv. The steps through XYZ and Luv are not offered. Results are compared with a tolerance of 1e-13. An input whose result is not a finite number is refused. `rgb_to_hsluv_many` converts a whole array in one call, which the original does not have. For input it does not cover it stops with an error. You build it yourself, and importing hsluv still loads the original.

### Is hsluv-blood faster than hsluv?

In the main task (Convert 500 colours to HSLuv, one call each) this project measured 5 ms for the original and 1.29 ms for the Blood version, which is 3.9 times faster. 1 of the 4 measured tasks was slower.

### Does hsluv-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
