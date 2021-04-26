@Jellayy 

Austin,

Interstingly, when you posted this, I was in the middle researching something very similar: the ability to generate time series datetimes of various frequencies and with and without weekends and/or holidays.  (I am working on to allow mplfinance users to better control the location and labeling of the time-axis tick marks, as well as the ability to extrapolate trend lines beyond the given data.)  The code you have written is fine, and I don't know if other techniques are any better, but I will post here two alternatives and people can decide for themselves.  I am going to document here more than just what is relevant to your use-case, simply as a way of solidifying what I've learned.

- The first technique is essentially the same as what you have written, except it uses methods from Pandas to generate dates. including the ability to generate only business days based on a specific calendar definition of weekends and/or holidays.
- The second technique is similar in that it generates the *times* for a set of dates, but the set of dates are extracted from your own data.  With this technique there is no need to worry about weekends, nor using the *correct* holiday calendar, since the only the dates present in the data are used.

### Pandas Time Series Functionality
Pandas provides the ability to generate a `pandas.DatetimeIndex` index object with a specified frequency.  The frequency may be intraday (such once per minute, every 15 minutes, per hour, etc.) or the frequency may be daily (every day), business days only, weekly, monthly, etc.  There is even a method to generate "business hours", that is, hourly data for a series of dates, but only between specified hours (such as 9am to 5pm).  This latter functionality is limited however in that it does not combine with other frequencies.  For example business hour data cannot be generated to skip weekends.  That said, there is a simple workaround for this limitation (see below).








```python
#!/usr/bin/env python
# coding: utf-8

import pandas as pd
import mplfinance as mpf
import yfinance as yf

from datetime import datetime
sd = datetime(2021, 4, 1)
ed = datetime(2021, 4, 7)
df = yf.download(tickers='GBPUSD=X', start=sd, end=ed, interval="30m")
df.index = df.index.tz_localize(None)
print('df.shape=',df.shape)
print(df.head())
print(df.tail())

# Extract unique dates from the intraday data:
# Don't take the last date, because yfinance ends last day early.
dates = pd.Series([d.date() for d in df.index]).unique()[0:-1]

# generate a list of open and close times, from the unique dates.
# also color the opens and the closes differently.
octimes = []
colors  = []
for d in dates:
    dt = pd.Timestamp(d)
    octimes.append(dt.replace(hour=9,minute=30))
    octimes.append(dt.replace(hour=16,minute=0))
    colors.append('b')
    colors.append('r')

# Plot with vertical lines at the market open and close times:
mpf.plot(df,type='candle',vlines=dict(vlines=octimes,colors=colors),title='\nGBP/USD')
```