### 1. How do I disable a Date from being tapped?

It's pretty much the same as any UIView.
You can disable a cell by setting userInteractionEnabled of the CalendarCell to true or false.

`userInteractionEnabled = false`

So let's say youre in the month of April, and you do not want a user to select the gray colored dates in the previous month of March or the gray colored dates in the future month of May, you can do the following.
```swift
// Assuming you're inside the CellView.swift class in the sample app
if cellState.belongsTo = .ThisMonth {
   self.userInteractionEnabled = true
} else {
   self.userInteractionEnabled = false
}
```
Cells can also be made hidden with the same approach. Just set the view's hidden property to false.

### 2. How can I get information about a particular cell on the screen?
You can get information on any displayed cell on the screen by simply calling this method:

`public func cellStatusForDateAtRow(row: Int, column: Int) -> CellState?`

This will return a CellState object of any date on the screen at the provided row and column.