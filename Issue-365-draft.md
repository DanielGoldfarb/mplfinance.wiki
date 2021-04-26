@Jellayy 

Austin,

Interstingly, when you posted this, I was in the middle researching something very similar: the ability to generate time series datetimes of various frequencies and with and without weekends and/or holidays.  (I am working on to allow mplfinance users to better control the location and labeling of the time-axis tick marks, as well as the ability to extrapolate trend lines beyond the given data.)  The code you have written is fine, and I don't know if other techniques are any better, but I will post here two alternatives and people can decide for themselves.  I am going to document here more than just what is relevant to your use-case, simply as a way of solidifying what I've learned.

- The first technique is essentially the same as what you have written, except it uses methods from Pandas to generate dates. including the ability to generate only business days based on a specific calendar definition of weekends and/or holidays.
- The second technique is similar in that it generates the *times* for a set of dates, but the set of dates are extracted from your own data.  With this technique there is no need to worry about weekends, nor using the *correct* holiday calendar, since the only the dates present in the data are used.

### Pandas Time Series Functionality
Pandas provides the ability to generate a `pandas.DatetimeIndex` index object with a specified frequency.  The frequency may be intraday (such once per minute, every 15 minutes, per hour, etc.) or the frequency may be daily (every day), business days only, weekly, monthly, etc.  There is even a method to generate "business hours", that is, hourly data for a series of dates, but only between specified hours (such as 9am to 5pm).  This latter functionality is limited however in that it does not combine with other frequencies.  For example, as far as I can tell it skips weekends, but it cannot skip holidays and it only ever generates *hourly* datetimes.  That said, there is a simple workaround for this limitation (see below).

The base pandas API for generating a DatetimeIndex of a specified frequency is either `date_range()` or `bdate_range()`.  We will use `bdate_range()`.  It appears to me that the only difference between these API's is that `bdate_range()` will accept business day calendars and custom holiday calendars; otherwise they are essentially the same.  Here are some examples:

---
```python
# Generate a time stamp every 15 minutes for the first 13 days of January:
# (notice that the generate stops as soon as Jan 13 is reached)
pd.bdate_range('1/1/2021','1/13/2021',freq='15min')

DatetimeIndex(['2021-01-01 00:00:00', '2021-01-01 00:15:00',
               '2021-01-01 00:30:00', '2021-01-01 00:45:00',
               '2021-01-01 01:00:00', '2021-01-01 01:15:00',
               '2021-01-01 01:30:00', '2021-01-01 01:45:00',
               '2021-01-01 02:00:00', '2021-01-01 02:15:00',
               ...
               '2021-01-12 21:45:00', '2021-01-12 22:00:00',
               '2021-01-12 22:15:00', '2021-01-12 22:30:00',
               '2021-01-12 22:45:00', '2021-01-12 23:00:00',
               '2021-01-12 23:15:00', '2021-01-12 23:30:00',
               '2021-01-12 23:45:00', '2021-01-13 00:00:00'],
              dtype='datetime64[ns]', length=1153, freq='15T')
```
---
```python
# Generate business days (exclude weekends) for the first 13 days of January:
pd.bdate_range('1/1/2021','1/13/2021',freq='B')

DatetimeIndex(['2021-01-01', '2021-01-04', '2021-01-05', '2021-01-06',
               '2021-01-07', '2021-01-08', '2021-01-11', '2021-01-12',
               '2021-01-13'],
              dtype='datetime64[ns]', freq='B')
```
---
```python
# Generate business days (exclude weekends *and* holidays) for the first 13 days of January:
# (notice Jan 1 is now excluded)
from pandas.tseries.holiday import USFederalHolidayCalendar
bday_us = pd.offsets.CustomBusinessDay(calendar=USFederalHolidayCalendar())
pd.bdate_range('1/1/2021','1/13/2021',freq=bday_us)

DatetimeIndex(['2021-01-04', '2021-01-05', '2021-01-06', '2021-01-07',
               '2021-01-08', '2021-01-11', '2021-01-12', '2021-01-13'],
              dtype='datetime64[ns]', freq='C')
```
---
```python
# In much of the middle east, business days are Sun-Thu (not Mon-Fri) ...
bday_me = pd.offsets.CustomBusinessDay(weekmask='Sun Mon Tue Wed Thu')
pd.bdate_range('1/1/2021','1/13/2021',freq=bday_me)

DatetimeIndex(['2021-01-03', '2021-01-04', '2021-01-05', '2021-01-06',
               '2021-01-07', '2021-01-10', '2021-01-11', '2021-01-12',
               '2021-01-13'],
              dtype='datetime64[ns]', freq='C')
```
---
```python
# Generate Business HOURS for the first 13 days of January
bhours = pd.offsets.BusinessHour(start='09:30',end='16:00')
pd.bdate_range('1/1/2021','1/13/2021',freq=bhours)
DatetimeIndex(['2021-01-01 09:30:00', '2021-01-01 10:30:00',
               '2021-01-01 11:30:00', '2021-01-01 12:30:00',
               '2021-01-01 13:30:00', '2021-01-01 14:30:00',
               '2021-01-01 15:30:00', '2021-01-04 10:00:00',
               '2021-01-04 11:00:00', '2021-01-04 12:00:00',
               '2021-01-04 13:00:00', '2021-01-04 14:00:00',
               '2021-01-04 15:00:00', '2021-01-05 09:30:00',
               ...
               '2021-01-08 15:00:00', '2021-01-11 09:30:00',
               '2021-01-11 10:30:00', '2021-01-11 11:30:00',
               '2021-01-11 12:30:00', '2021-01-11 13:30:00',
               '2021-01-11 14:30:00', '2021-01-11 15:30:00',
               '2021-01-12 10:00:00', '2021-01-12 11:00:00',
               '2021-01-12 12:00:00', '2021-01-12 13:00:00',
               '2021-01-12 14:00:00', '2021-01-12 15:00:00'],
              dtype='datetime64[ns]', freq='BH')
```
---
Unfortunately, the pandas date range generators do not allow ***combining*** frequencies.  So, for example, I cannot directly generate a DatetimeIndex with a timestamp every 15 minutes, but only from 9:30am till 4pm, and excluding weekends and holidays.  The simple workaround for this is:
1. First generate a "daily" DatetimeIndex (which, if desired, excludes weekends and/or holidays)
2. Then loop through the generated dates generating a 9:30-16:00 DatetimeIndex for each date (at a desired intraday frequency)
3. Finally ***union*** (join together) all of these DatetimeIndexes into a single DatetimeIndex
```python
bday_us = pd.offsets.CustomBusinessDay(calendar=USFederalHolidayCalendar())
dtindex = pd.bdate_range('1/1/2021','1/13/2021',freq=bday_us)
ixlist  = []
for dt in dtindex:
    d1 = dt.replace(hour=9,minute=30)
    d2 = dt.replace(hour=16,minute=1) # make sure to include 16:00
    # Here we must use `date_range()` instead of `bdate_range()`
    ixlist.append(pd.date_range(d1,d2,freq='30min'))
trading_index = ixlist[0].union_many(ixlist[1:])
print(trading_index[range(16)])
print('...')
print(trading_index[range(63,77)])
print('...')
print(trading_index[range(-16,0)])

DatetimeIndex(['2021-01-04 09:30:00', '2021-01-04 10:00:00',
               '2021-01-04 10:30:00', '2021-01-04 11:00:00',
               '2021-01-04 11:30:00', '2021-01-04 12:00:00',
               '2021-01-04 12:30:00', '2021-01-04 13:00:00',
               '2021-01-04 13:30:00', '2021-01-04 14:00:00',
               '2021-01-04 14:30:00', '2021-01-04 15:00:00',
               '2021-01-04 15:30:00', '2021-01-04 16:00:00',
               '2021-01-05 09:30:00', '2021-01-05 10:00:00'],
              dtype='datetime64[ns]', freq=None)
...
DatetimeIndex(['2021-01-08 13:00:00', '2021-01-08 13:30:00',
               '2021-01-08 14:00:00', '2021-01-08 14:30:00',
               '2021-01-08 15:00:00', '2021-01-08 15:30:00',
               '2021-01-08 16:00:00', '2021-01-11 09:30:00',
               '2021-01-11 10:00:00', '2021-01-11 10:30:00',
               '2021-01-11 11:00:00', '2021-01-11 11:30:00',
               '2021-01-11 12:00:00', '2021-01-11 12:30:00'],
              dtype='datetime64[ns]', freq=None)
...
DatetimeIndex(['2021-01-12 15:30:00', '2021-01-12 16:00:00',
               '2021-01-13 09:30:00', '2021-01-13 10:00:00',
               '2021-01-13 10:30:00', '2021-01-13 11:00:00',
               '2021-01-13 11:30:00', '2021-01-13 12:00:00',
               '2021-01-13 12:30:00', '2021-01-13 13:00:00',
               '2021-01-13 13:30:00', '2021-01-13 14:00:00',
               '2021-01-13 14:30:00', '2021-01-13 15:00:00',
               '2021-01-13 15:30:00', '2021-01-13 16:00:00'],
              dtype='datetime64[ns]', freq=None)
```
---
Now, in your particular use case, you only want two timestamps per day (9:30 and 16:00),
so instead of calling `pd.date_range()` we simply create those two dates:
```python
bday_us = pd.offsets.CustomBusinessDay(calendar=USFederalHolidayCalendar())
dtindex = pd.bdate_range('1/1/2021','1/13/2021',freq=bday_us)
octimes = [] # open and close times
for dt in dtindex:
    octimes.append(dt.replace(hour=9,minute=30))
    octimes.append(dt.replace(hour=16,minute=0))
print(octimes)
```
As you can see, this technique, as you can see, is *very* similar to [**the code here**](https://github.com/matplotlib/mplfinance/issues/365#issuecomment-819216527) but it does allow for holidays.

---
### Extracting Unique Dates from your Data

When wanting to generate open and close times for an existing data set, it may be simpler to get the buesiness dates from the data (instead of generating the dates).  The code below does this.  


```python
#!/usr/bin/env python
# coding: utf-8

import pandas as pd
import mplfinance as mpf

df = pd.read_csv('../data/gbpusd_yf20210401-0407.csv',index_col=0,parse_dates=True)
df.index = df.index.tz_localize(None)
print('df.shape=',df.shape)
print(df.head())
print(df.tail())

# Extract unique dates from the intraday data:
dates = pd.Series([d.date() for d in df.index]).unique()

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
# mc = mpf.make_marketcolors(base_mpf_style='yahoo')
# s  = mpf.make_mpf_style(base_mpf_style='nightclouds',marketcolors=mc)
# mpf.plot(df,type='candle',vlines=dict(vlines=octimes,colors=colors),style=s)
mpf.plot(df,type='candle',vlines=dict(vlines=octimes,colors=colors),title='\nGBP/USD')
```
The result:


---
The data file for the above example was generated as follows:
```python
import pandas as pd
import yfinance as yf
from datetime import datetime
sd = datetime(2021, 4, 1)
ed = datetime(2021, 4, 7)
df = yf.download(tickers='GBPUSD=X', start=sd, end=ed, interval="30m")
df.index = df.index.tz_localize(None)
df.to_csv('gbpusd_yf20210401-0407.csv')
```
