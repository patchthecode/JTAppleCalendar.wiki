### 1. How do I disable a Date from being tapped? / How do I make dates invisible?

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
Cells can also be made hidden with the same approach. Just set the view's hidden property to false. The following line of code will only hide dates belonging to the previous month.

```swift
if cellState.dateBelongsTo == .PreviousMonthWithinBoundary {
    self.hidden = false
} else {
    self.hidden = true
}
```

### 2. How can I get information about a particular cell on the screen?
You can get information on any displayed cell on the screen by simply calling this method:

`public func cellStatusForDateAtRow(row: Int, column: Int) -> CellState?`

This will return a CellState object of any date on the screen at the provided row and column.

### 3. How do I add a section header?
If you are adding section headers you do it as follows:

1) create a yourCustomHeader.xib file and design it how ever you want. Follow the same steps for creating the custom cell shown in the the [Getting Started](https://github.com/patchthecode/JTAppleCalendar/wiki/Setup-the-calendar-in-this-quick-tutorial) tutorial. The only difference is that the view should be a subclass of `JTAppleHeaderView`. All other steps is the same

2) Register your class just like you did the cell in the tutorial.
```swift
calendarView.registerHeaderViewXibs(fileNames: ["PinkSectionHeaderView"])
```
3) Finally, If youre registering only one header, then you *must* implement the following 2 delegate methods:
```swift
func calendar(calendar: JTAppleCalendarView, sectionHeaderSizeForDate date: (startDate: NSDate, endDate: NSDate)) -> CGSize 
func calendar(calendar: JTAppleCalendarView, isAboutToDisplaySectionHeader header: JTAppleHeaderView, date: (startDate: NSDate, endDate: NSDate), identifier: String)
```

If you registered more than one header however, you must implement additional method:
```swift
func calendar(calendar: JTAppleCalendarView, sectionHeaderIdentifierForDate date: (startDate: NSDate, endDate: NSDate)) -> String?
```
### 4. I have some dates from a server, how do I have them selected before my application starts?
You can have them selected by using the selectDate function.

```swift
self.calendarView.selectDates([NSDate()])
```
Keep in mind that this function triggers the didSelect delegate. Sometimes, you may not want this delegate to be called. In that case you can use the other options of this same function.

```swift
self.calendarView.selectDates([NSDate()], triggerSelectionDelegate: false)
```

**Note:** If you called a `calendarView.reloadData()` function, and you want to do a selection right afterward. Then doing it like the following will not work properly:

```swift
// Common mistake
calendarView.reloadData()
self.calendarView.selectDates([NSDate()])
```
This may not work because `reloadData()` occurs on another thread. Below is the proper way
```swift
// Proper way
calendarView.reloadData() {
    self.calendarView.selectDates([NSDate()])
}
```


### 5. Common reloading patterns

1) No scrolling on `viewDidload()`. We just want to setup our labels with the current date
```swift
override func viewDidLoad() {
...
    calendarView.reloadData()
    let currentDate = self.calendarView.currentCalendarDateSegment()
}
```
2) We just reloaded the calendarView. We want to scroll to a particular date
```swift
override func viewDidLoad() {
...
    calendarView.reloadData()
    // You can do any of the following based on your needs

    //1. This automatically triggers your delegates
    calendarView.scrollToDate(myDate) 

    //2. Self explanatory. 
    calendarView.scrollToDate(myDate, triggerScrollToDateDelegate: false)

    //3. After we reload, we may want to scroll to a date and run some code when scrolling completes.
    //   If code needs to be run after the scrolling, it must be placed in the trailing closure
    calendarView.scrollToDate(myDate, triggerScrollToDateDelegate: false){
        let currentDate = self.calendarView.currentCalendarDateSegment()
    }
}
```
3) You can also accomplish the same as above with the following code

```swift
calendarView.reloadData(withAnchorDate: myDate){
    let currentDate = self.calendarView.currentCalendarDateSegment()
}
```
