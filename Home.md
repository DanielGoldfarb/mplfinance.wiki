### Version 0.12.5 Enhancements and Bug Fixes:
#### Enhancements
- Subplots: Create up to 10 "panels"
  - Can modify relative sizes of panels
  - Can modify which is "main" panel
  - Can modify which is "volume" panel
  - addplot can plot to any panel
  - MACD example
- support bar charts in addplot (`type=` 'line', 'scatter', or 'bar')
- ability to custom format date/time labels
- ability to rotate date/time labels
- ability to turn axis off (make axis invisible)
- new algorithm for adjustment of candle widths, line widths, volume widths, ohlc tick widths **default change**
  - ability to scale the algorithm (up or down)
  - ability to override the algorithm (i.e. set width and linewidth of volume bars, candles, ohlc bars. (iss num 81))
- close plot when not needed to stay open **default change**
  - fixes "20 open plots" warning
  - removed code to close plots from regression tests: no longer needed
- support NaNs in data to indicate missing data (also fix bug related to min/max and mav when NaNs in data) **default change**
  - allows display low liquidity
  - remove support for -1 meaning missing data.  -1 is now considered valid data.
- support tight_layout
- support fill_between
- remove rcParams context: modifications made by mplfinance are now availabile after calling mplfinance. **default change**
#### Bug Fixes
- fix bug displaying a single candle
- fix bug "StatisticsError" when only a single data point
- fix poor choice of default color for ` type=line ` chart **default change**
- fix `savefig` Figure Facecolor bug
- fix ohlc bars color in "blueskies" style **default change**
