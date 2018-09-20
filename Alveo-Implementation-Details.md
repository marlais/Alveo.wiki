Alveo has some specific implementation details that you need to know:

# Symbol and Timeframe parameters
The symbol and timeframe parameters are not implemented in Alveo. It is not possible to get data from any other symbol or any other timeframe other than the symbol and the timeframe to which the Indicator or EA are attached. The values for these parameters should be null (Chart symbol) for symbol and 0 (current timeframe) for the timeframe.