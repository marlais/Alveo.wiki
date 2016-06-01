# Indicator API

The following group of methods intended for calculation of standard and custom indicators

## Accelerator Oscillator
Calculates the Bill Williams' Accelerator/Decelerator oscillator and returns its value.

```csharp
 public double iAC(string symbol, int timeFrame, int shift)
 ```

#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Bill Williams' Accelerator/Decelerator oscillator.

#### Example
```csharp
 double result = iAC(null,0,1);
 ```
## Accumulation/Distribution
Calculates the Accumulation/Distribution indicator and returns its value.

```csharp
public double iAD(string symbol, int timeframe, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Accumulation/Distribution indicator.

#### Example
```csharp
double result = iAD(null,0,1);
```
## Average Directional Index
Calculates the Average Directional Movement Index indicator and returns its value.

```csharp
public double iADX(string symbol, int timeframe, int period, int applied_price, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **mode** - Indicator line index. It can be any of the Indicators line identifiers enumeration value.
 * 0 - MODE_MAIN
 * 1 - MODE_PLUSDI
 * 2 - MODE_MINUSDI.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
 * Numerical value of the Average Directional Movement Index indicator.

#### Example
```csharp
double result = iADX(null,0,14,PRICE_HIGH,MODE_MAIN,0)
```
## Alligator
Calculates the Alligator indicator and returns its value.

```csharp
public double iAlligator(string symbol, int timeframe, int jaw_period, int jaw_shift,
                         int teeth_period,int teeth_shift, int lips_period, int lips_shift,
                         int ma_method,int applied_price,int mode, int shift)
 ```

#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **jaw_period** - Blue line averaging period (Alligator's Jaw).
* **jaw_shift** - Blue line shift relative to the chart.
* **teeth_period** - Red line averaging period (Alligator's Teeth).
* **teeth_shift** - Red line shift relative to the chart.
* **lips_period** - Green line averaging period (Alligator's Lips).
* **lips_shift** - Green line shift relative to the chart.
* **ma_method** - MA method. It can be any of Moving Average methods. It can be any of ENUM_MA_METHOD enumeration values.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **mode** - Data source, identifier of the indicator line. It can be any of the following values:
  * MODE_GATORJAW - Gator Jaw (blue) balance line,
  * MODE_GATORTEETH - Gator Teeth (red) balance line,
  * MODE_GATORLIPS - Gator Lips (green) balance line.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Alligator indicator.

#### Example
```csharp
 double result = iAlligator(null,0,13,8,8,5,5,3,MODE_SMMA,PRICE_MEDIAN,MODE_GATORJAW,1);
 ```
## Awesome Oscillator
Calculates the Awesome oscillator and returns its value.

```csharp
public double iAO(string symbol, int timeframe, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of Awesome oscillator indicator.

#### Example
```csharp
double result = iAO(null,0,2);
```

## Average True Range
Calculates the Average True Range indicator and returns its value.

```csharp
public double iATR(string symbol, int timeframe, int period, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Average True Range indicator.

#### Example
```csharp
double result = iATR(null,0,20,0);
```

## Bears Power
Calculates the Bears Power indicator and returns its value.

```csharp
public double iBearsPower(string symbol, int timeframe, int period, int applied_price, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Bears Power indicator.

#### Example
```csharp
double result = iBearsPower(null,0,13,PRICE_CLOSE,0);
```

## Bollinger Bands
Calculates the Bollinger Bands indicator and returns its value.

```csharp
public double iBands(string symbol, int timeframe, int period, int deviation, int bands_shift,
                     int applied_price, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period to calculate the main line.
* **deviation** - Number of standard deviations from the main line.
* **bands_shift** - The indicator shift relative to the chart.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **mode** - Indicator line index. It can be any of the Indicators line identifiers enumeration value.
  * 0 - MODE_MAIN
  * 1 - MODE_UPPER
  * 2 - MODE_LOWER.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Bollinger Bands indicator.

#### Example
```csharp
if(iBands(null,0,20,2,0,PRICE_LOW,MODE_LOWER,0)>Low[0]) return(0);
```

## Calculation of Bollinger Bands indicator on data, stored in a numeric array
Calculates the Bollinger Bands indicator on data, stored in array, and returns its value.

```csharp
public double iBandsOnArray(Array array, int total, int period, int deviation, int bands_shift,
                            int mode, int shift)
```
#### Parameters
* **array** - Array with data.
* **total** - The number of items to be counted. 0 means the whole array.
* **period** - Averaging period to calculate the main line.
* **deviation** - Number of standard deviations from the main line.
* **bands_shift** - The indicator shift relative to the chart.
* **mode** - Indicator line index. It can be any of the Indicators line identifiers enumeration value.
  * 0 - MODE_MAIN
  * 1 - MODE_UPPER
  * 2 - MODE_LOWER.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Bollinger Bands indicator, calculated on data, stored in array.

#### Note
* Unlike iBands(...), the iBandsOnArray() function does not take data by symbol name, timeframe, the applied price. The price data must be previously prepared. The indicator is calculated from left to right. To access to the array elements as to a series array (i.e., from right to left), one has to use the ArraySetAsSeries() function.

#### Example
```csharp
if(iBandsOnArray(ExtBuffer,total,2,0,0,MODE_LOWER,0)>Low[0]) return(0);
```

## Bulls Power
Calculates the Bulls Power indicator and returns its value.

```csharp
public double iBullsPower(string symbol, int timeframe, int period, int applied_price, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Bulls Power indicator.

#### Example
```csharp
double result = iBullsPower(null,0,13,PRICE_CLOSE,0);
```

## Commodity Channel Index
Calculates the Commodity Channel Index indicator and returns its value.

```csharp
public double iCCI(string symbol, int timeframe, int period, int applied_price, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Commodity Channel Index indicator.

#### Example
```csharp
if(iCCI(Symbol(),0,12,PRICE_TYPICAL,0)>iCCI(Symbol(),0,20,PRICE_TYPICAL,0)) return 0;
```

## Calculation of Commodity Channel Index indicator on data, stored in a numeric array
Calculates the Commodity Channel Index indicator on data, stored in array, and returns its value.

```csharp
public double iCCIOnArray(Array array, int total, int period, int shift)
```
#### Parameters
* **array** - Array with data.
* **total** - The number of items to be counted. 0 means the whole array.
* **period** - Averaging period for calculation.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Commodity Channel Index indicator, calculated on data, stored in array.

#### Note
* Unlike iCCI(...), the iCCIOnArray() function does not take data by symbol name, timeframe, the applied price. The price data must be previously prepared. The indicator is calculated from left to right. To access to the array elements as to a series array (i.e., from right to left), one has to use the ArraySetAsSeries() function.

#### Example
```csharp
if(iCCIOnArray(ExtBuffer,total,12,0)>iCCIOnArray(ExtBuffer,total,20,0)) return 1;
```

## Envelopes
Calculates the Envelopes indicator and returns its value.

```csharp
public double iEnvelopes(string symbol, int timeframe, int ma_period, int ma_method, int ma_shift,
                         int applied_price, double deviation, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **ma_period** - Averaging period for calculation of the main line.
* **ma_method** - Moving Average method. It can be any of ENUM_MA_METHOD enumeration values.
* **ma_shift** - MA shift. Indicator line offset relate to the chart by timeframe.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **deviation** - Number of standard deviations from the main line.
* **mode** - Indicator line index. It can be any of the Indicators line identifiers enumeration value.
  * 0 - MODE_MAIN
  * 1 - MODE_UPPER
  * 2 - MODE_LOWER.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Envelopes indicator.

#### Example
```csharp
double result = iEnvelopes(null,0,13,MODE_SMA,10,PRICE_CLOSE,0.2,MODE_UPPER,0);
```

## Calculation of Envelopes indicator on data, stored in a numeric array
Calculates the Envelopes indicator on data, stored in array, and returns its value.

```csharp
public double iEnvelopesOnArray(Array array, int total, int ma_period, int ma_method, int ma_shift,
                                double deviation, int mode, int shift)
```
#### Parameters
* **array** - Array with data.
* **total** - The number of items to be counted. 0 means the whole array.
* **ma_period** - Averaging period for calculation of the main line.
* **ma_method** - Moving Average method. It can be any of ENUM_MA_METHOD enumeration values.
* **ma_shift** - MA shift. Indicator line offset relate to the chart by timeframe.
* **deviation** - Percent deviation from the main line.
* **mode** - Indicator line index. It can be any of the Indicators line identifiers enumeration value.
  * 0 - MODE_MAIN
  * 1 - MODE_UPPER
  * 2 - MODE_LOWER.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Envelopes indicator, calculated on data, stored in array.

#### Note
* Unlike iEnvelopes(...), the iEnvelopesOnArray() function does not take data by symbol name, timeframe, the applied price. The price data must be previously prepared. The indicator is calculated from left to right. To access to the array elements as to a series array (i.e., from right to left), one has to use the ArraySetAsSeries() function.

#### Example
```csharp
double result = iEnvelopesOnArray(ExtBuffer,10,13,MODE_SMA,0,0.2,MODE_UPPER,0);
```

## Force Index
Calculates the Force Index indicator and returns its value.

```csharp
public double iForce(string symbol, int timeframe, int period, int ma_method, int applied_price,
                     int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **ma_method** - Moving Average method. It can be any of ENUM_MA_METHOD enumeration values.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Force Index indicator.

#### Example
```csharp
double result = iForce(NULL,0,13,MODE_SMA,PRICE_CLOSE,0);
```

## Fractals
Calculates the Fractals indicator and returns its value.

```csharp
public double iFractals(string symbol, int timeframe, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **mode** - Indicator line index. It can be any of the Indicators line identifiers enumeration value
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Fractals indicator.

#### Example
```csharp
double result = iFractals(NULL,0,MODE_UPPER,3);
```

## Gator Oscillator
Calculates the Gator oscillator and returns its value.

```csharp
public double iGator(string symbol, int timeframe, int jaw_period, int jaw_shift, int teeth_period,
                     int teeth_shift, int lips_period, int lips_shift, int ma_method,
                     int applied_price, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **jaw_period** - Blue line averaging period (Alligator's Jaw).
* **jaw_shift** - Blue line shift relative to the chart.
* **teeth_period** - Red line averaging period (Alligator's Teeth).
* **teeth_shift** - Red line shift relative to the chart.
* **lips_period** - Green line averaging period (Alligator's Lips).
* **lips_shift** - Green line shift relative to the chart.
* **ma_method** - MA method. It can be any of Moving Average methods. It can be any of ENUM_MA_METHOD enumeration values.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **mode** - Data source, identifier of the indicator line. It can be any of the following values:
  * MODE_GATORJAW - Gator Jaw (blue) balance line,
  * MODE_GATORTEETH - Gator Teeth (red) balance line,
  * MODE_GATORLIPS - Gator Lips (green) balance line.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Gator oscillator.

#### Note
* The oscillator displays the difference between the Alligator red and blue lines (the upper histogram) and that between red and green lines (the lower histogram).

#### Example
```csharp
double result = iGator(null,0,13,8,8,5,5,3,MODE_SMMA,PRICE_MEDIAN,MODE_UPPER,1);
```

## Ichimoku Kinko Hyo
Calculates the Ichimoku Kinko Hyo indicator and returns its value.

```csharp
public double iIchimoku(string symbol, int timeframe, int tenkan_sen, int kijun_sen,
                        int senkou_span_b, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **tenkan_sen** - Tenkan Sen averaging period.
* **kijun_sen** - Kijun Sen averaging period.
* **senkou_span_b** - Senkou SpanB averaging period.
* **mode** - Source of data. It can be one of the Ichimoku Kinko Hyo mode enumeration:
  * 1 - MODE_TENKANSEN
  * 2 - MODE_KIJUNSEN
  * 3 - MODE_SENKOUSPANA
  * 4 - MODE_SENKOUSPANB
  * 5 - MODE_CHIKOUSPAN
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Ichimoku Kinko Hyo indicator.

#### Example
```csharp
double tenkan_sen=iIchimoku(null,0,9,26,52,MODE_TENKANSEN,1);
```

## Market Facilitation Index by Bill Williams
Calculates the Market Facilitation Index indicator and returns its value.

```csharp
public double iBWMFI(string symbol, int timeframe, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Market Facilitation Index indicator.

#### Example
```csharp
double result = iBWMFI(NULL,10,0);
```

## Momentum
Calculates the Momentum indicator and returns its value.

```cs
public double iMomentum(string symbol, int timeframe, int period, int applied_price, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Momentum indicator.

#### Example
```csharp
if(iMomentum(null,0,12,PRICE_CLOSE,0)>iMomentum(null,0,20,PRICE_CLOSE,0)) return 0;
```

## Calculation of Momentum indicator on data, stored in a numeric array
Calculates the Momentum indicator on data, stored in array, and returns its value.

```csharp
public double iMomentumOnArray(Array array, int total, int period, int shift)
```
#### Parameters
* **array** - Array with data.
* **total** - The number of items to be counted. 0 means the whole array.
* **period** - Averaging period (amount of bars) for calculation of price changes.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Note
* Unlike iMomentum(...), the iMomentumOnArray() function does not take data by symbol name, timeframe, the applied price. The price data must be previously prepared. The indicator is calculated from left to right. To access to the array elements as to a series array (i.e., from right to left), one has to use the ArraySetAsSeries() function.

#### Example
```csharp
if(iMomentumOnArray(mybuffer,100,12,0)>iMomentumOnArray(mybuffer,100,20,0)) return 0;
```

## Money Flow Index
Calculates the Money Flow Index indicator and returns its value.

```csharp
public double iMFI(string symbol, int timeframe, int period, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Money Flow Index indicator.

#### Example
```csharp
if(iMFI(null,0,14,0)>iMFI(null,0,14,1)) return 0;
```

## Moving Average
Calculates the Moving Average indicator and returns its value.

```cs
protected double iMA(string symbol, int timeFrame, int period, int maShift, int maMethod,
                     int appliedPrice, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **maShift** - MA shift. Indicators line offset relate to the chart by timeframe.
* **maMethod** - Moving Average method. It can be any of ENUM_MA_METHOD enumeration values.
* **appliedPrice** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Moving Average indicator.

#### Example
```csharp
double result = iMA(null,0,13,8,MODE_SMMA,PRICE_MEDIAN,0);
```

## Calculation of Moving Average indicator on data, stored in a numeric array
Calculates the Moving Average indicator on data, stored in array, and returns its value.

```csharp
public double iMAOnArray(Array array, int total, int period, int ma_shift, int ma_method, int shift)
```
#### Parameters
* **array** - Array with data.
* **total** - The number of items to be counted. 0 means the whole array.
* **period** - Averaging period for calculation.
* **ma_shift** - MA shift. Indicators line offset relate to the chart by timeframe.
* **ma_method** - Moving Average method. It can be any of ENUM_MA_METHOD enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Note
* Unlike iMA(...), the iMAOnArray() function does not take data by symbol name, timeframe, the applied price. The price data must be previously prepared. The indicator is calculated from left to right. To access to the array elements as to a series array (i.e., from right to left), one has to use the ArraySetAsSeries() function.

#### Returns
* Numerical value of the Moving Average indicator, calculated on data, stored in array.

#### Example
```csharp
double macurrent=iMAOnArray(ExtBuffer,0,5,0,MODE_LWMA,0);
double macurrentslow=iMAOnArray(ExtBuffer,0,10,0,MODE_LWMA,0);
double maprev=iMAOnArray(ExtBuffer,0,5,0,MODE_LWMA,1);
double maprevslow=iMAOnArray(ExtBuffer,0,10,0,MODE_LWMA,1);
```

## Moving Average of Oscillator (MACD histogram)
Calculates the Moving Average of Oscillator indicator and returns its value.

```csharp
public double iOsMA(string symbol, int timeframe, int fast_ema_period, int slow_ema_period,
                    int signal_period, int applied_price, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **fast_ema_period** - Fast EMA averaging period.
* **slow_ema_period** - Slow EMA averaging period.
* **signal_period** - Signal line averaging period.
* **appliedPrice** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Moving Average of Oscillator.

#### Example
```csharp
if(iOsMA(NULL,0,12,26,9,PRICE_OPEN,1)>iOsMA(NULL,0,12,26,9,PRICE_OPEN,0)) return 0;
```

## Moving Averages Convergence-Divergence
Calculates the Moving Averages Convergence/Divergence indicator and returns its value.

```csharp
public double iMACD(string symbol, int timeFrame, int fastEmaPeriod, int slowEmaPeriod,
                    int signalPeriod, int appliedPrice, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **fastEmaPeriod** - Fast EMA averaging period.
* **slowEmaPeriod** - Slow EMA averaging period.
* **signalPeriod** - Signal line averaging period.
* **appliedPrice** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Moving Average of Oscillator indicator.

#### Example
```csharp
if(iMACD(null,0,12,26,9,PRICE_CLOSE,MODE_MAIN,0)>iMACD(null,0,12,26,9,PRICE_CLOSE,MODE_SIGNAL,0)) return 0;
```

## On Balance Volume
Calculates the On Balance Volume indicator and returns its value.

```csharp
public double iOBV(string symbol, int timeframe, int applied_price, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the On Balance Volume indicator.

#### Example
```csharp
double result = iOBV(null,0,PRICE_CLOSE,1);
```

## Parabolic Stop And Reverse System
Calculates the Parabolic Stop and Reverse system indicator and returns its value.

```csharp
public double iSAR(string symbol, int timeframe, double step, double maximum, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **step** - The step of price increment, usually 0.02.
* **maximum** - The maximum step, usually 0.2.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Parabolic Stop and Reverse system indicator.

#### Example
```csharp
if(iSAR(null,0,0.02,0.2,0)>Close[0]) return 0;
```

## Relative Strength Index
Calculates the Relative Strength Index indicator and returns its value.

```csharp
public double iRSI(string symbol, int timeframe, int period, int applied_price, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Relative Strength Index indicator.

#### Example
```csharp
if(iRSI(null,0,14,PRICE_CLOSE,0)>iRSI(null,0,14,PRICE_CLOSE,1)) return 0;
```

## Calculation of Momentum indicator on data, stored in a numeric array
Calculates the Relative Strength Index indicator on data, stored in array, and returns its value.

```csharp
public double iRSIOnArray(Array array, int total, int period, int shift)
```
#### Parameters
* **array** - Array with data.
* **total** - The number of items to be counted. 0 means the whole array.
* **period** - Averaging period for calculation.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Note
* Unlike iRSI(...), the iRSIOnArray() does not take data by symbol name, timeframe, the applied price. The price data must be previously prepared. The indicator is calculated from left to right. To access to the array elements as to a series array (i.e., from right to left), one has to use the ArraySetAsSeries() function.

#### Example
```csharp
if(iRSIOnArray(ExtBuffer,1000,14,0)>iRSI(null,0,14,PRICE_CLOSE,1)) return 0;
```

## Relative Vigor Index
Calculates the Relative Vigor Index indicator and returns its value.

```csharp
public double iRVI(string symbol, int timeframe, int period, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **mode** - Indicator line index. It can be any of Indicators line identifiers enumeration value.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Relative Vigor Index indicator.

#### Example
```csharp
double result = iRVI(NULL,0,10,MODE_MAIN,0);
```

## Standard Deviation
Calculates the Standard Deviation indicator and returns its value.

```csharp
public double iStdDev(string symbol, int timeframe, int ma_period, int ma_shift, int ma_method,
                      int applied_price, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **ma_period** - Moving Average period.
* **ma_shift** - Moving Average shift.
* **ma_method** - Moving Average method. It can be any of ENUM_MA_METHOD enumeration values.
* **applied_price** - Applied price. It can be any of ENUM_APPLIED_PRICE enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Standard Deviation indicator.

#### Example
```csharp
double result = iStdDev(null,0,10,0,MODE_EMA,PRICE_CLOSE,0);
```

## Calculation of Standard Deviation indicator on data, stored in a numeric array
Calculates the Standard Deviation indicator on data, stored in array, and returns its value.

```csharp
public double iStdDevOnArray(Array array, int total, int ma_period, int ma_shift, int ma_method,
                             int shift)
```
#### Parameters
* **array** - Array with data.
* **total** - The number of items to be counted. 0 means the whole array.
* **ma_period** - Moving Average period.
* **ma_shift** - Moving Average shift.
* **ma_method** - Moving Average method. It can be any of ENUM_MA_METHOD enumeration values.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Note
* Unlike iStdDev(...), the iStdDevOnArray() does not take data by symbol name, timeframe, the applied price. The price data must be previously prepared. The indicator is calculated from left to right. To access to the array elements as to a series array (i.e., from right to left), one has to use the ArraySetAsSeries() function.

#### Example
```csharp
double result = iStdDevOnArray(ExtBuffer,100,10,0,MODE_EMA,0);
```

## Stochastic Oscillator
Calculates the Stochastic Oscillator and returns its value.

```csharp
public double iStochastic(string symbol, int timeframe, int KPeriod, int DPeriod, int slowing,
                          int method, int price_field, int mode, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **KPerid** - Period of the %K line.
* **DPeriod** - Period of the %D line.
* **slowing** - Slowing value.
* **method** - Moving Average method. It can be any of ENUM_MA_METHOD enumeration values.
* **price_field** - Price field parameter. Can be one of this values:
  * 0 - Low/High
  * 1 - Close/Close.
* **mode** - Indicator line index. It can be any of the Indicators line identifiers enumeration value:
  * 0 - MODE_MAIN
  * 1 - MODE_SIGNAL.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Stochastic Oscillator.

#### Example
```csharp
if(iStochastic(null,0,5,3,3,MODE_SMA,0,MODE_MAIN,0)>iStochastic(null,0,5,3,3,MODE_SMA,0,MODE_SIGNAL,0)) return 0;
```

## Williams' Percent Range
Calculates the  Larry Williams' Percent Range and returns its value.

```csharp
public double iWPR(string symbol, int timeframe, int period, int shift)
```
#### Parameters
* **symbol** - Symbol name on the data of which the indicator will be calculated. null means the current symbol.
* **timeFrame** - Timeframe. It can be any of ENUM_TIMEFRAMES enumeration values. 0 means the current chart timeframe.
* **period** - Averaging period for calculation.
* **shift** - Index of the value taken from the indicator buffer (shift relative to the current bar the given amount of periods ago).

#### Returns
* Numerical value of the Larry Williams' Percent Range indicator.

#### Example
```csharp
if(iWPR(null,0,14,0)>iWPR(null,0,14,1)) return 0;
```
