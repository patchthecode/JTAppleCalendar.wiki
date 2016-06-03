

### 1. [How do I disable a Date from being tapped]?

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

### 3. How do I add a section header?
If you are adding section headers you do it as follows:

1. create a yourCustomHeader.xib file and design it how ever you want. Follow the same steps for creating the custom cell shown in the the [Getting Started](https://github.com/patchthecode/JTAppleCalendar/wiki/Setup-the-calendar-in-this-quick-tutorial) tutorial. The only difference is that the view should be a subclass of `JTAppleHeaderView`. All other steps is the same
2. Register your class just like you did the cell in the tutorial.
```swift
calendarView.registerHeaderViewXibs(fileNames: ["PinkSectionHeaderView"])
```
3. Finally, If youre registering only one header, then you *must* implement the following 2 delegate methods:
```swift
func calendar(calendar: JTAppleCalendarView, sectionHeaderSizeForDate date: (startDate: NSDate, endDate: NSDate)) -> CGSize 
func calendar(calendar: JTAppleCalendarView, isAboutToDisplaySectionHeader header: JTAppleHeaderView, date: (startDate: NSDate, endDate: NSDate), identifier: String)
```
[How do I disable a Date from being tapped?](#300)
If you registered more than one header however, you must implement additional method:
```swift
func calendar(calendar: JTAppleCalendarView, sectionHeaderIdentifierForDate date: (startDate: NSDate, endDate: NSDate)) -> String?
```