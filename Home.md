### Description
Implement a method #stock_picker that takes in an array of stock prices, one for each hypothetical day. It should return a pair of days representing the best day to buy and the best day to sell. Days start at 0.

stock_picker([17,3,6,9,15,8,6,1,10]) => [1,4] # for a profit of $15 - $3 = $12 

Quick Tips:

You need to buy before you can sell Pay attention to edge cases like when the lowest day is the last day or the highest day is the first day.

`$ rubocop stock_picker.rb`

`Inspecting 1 file .`

`1 file inspected, no offenses detected`

### Usage

`day_prices = [17,3,6,9,15,8,6,1,10]`

`obj = StockPicker.new(day_prices)`

`obj.stock_picker`

### Output
`Bought at  on day 1`
`Sold at 5 on day 4`
`Maximum profit is: 12`

It returns the day indices of the corresponding maximum profit

`=> [1, 4]`


