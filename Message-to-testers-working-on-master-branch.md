## Derprecated properties
Version 5.0.0 branch has brought with it some changes.
The follow properties are deprecated and no longer works.

```swift
calendarView.pagingEnabled = true
calendarView.scrollResistance = 0.75
calendarView.cellSnapsToEdge = true
```

please remove it if you are using it. It has been replaced by one property:
```swift
calendarView.scrollingMode
```
You can set it up in the following ways. The names are pretty self explainatory.

1. `calendarView.scrollingMode = .StopAtEachCalendarFrameWidth`
This will cause the calendar to scroll, such that it stops at a fixed interval with each scroll. The fixed interval = the width of the calendaView. This mode is identical to the old `calendarView.paging = true`

2. `calendarView.scrollingMode = .StopAtEachSection`
3. `calendarView.scrollingMode = .StopAtEach(customInterval: someValue)`


4. `calendarView.scrollingMode = .NonStopToSection(withResistance: someValue)`
This will cause the calendar to have smooth scroll without stopping. But when it does stop, it will snap to a section.

5. `calendarView.scrollingMode = .NonStopToCell(withResistance: someValue)`
This will cause the calendar to have smooth scroll without stopping. But when it does stop, it will snap to a cell.

6. `calendarView.scrollingMode = .NonStopTo(customInterval: val1, withResistance: val2)`
This will cause the calendar to have smooth scroll without stopping. But when it does stop, it will snap to a custom value you have set.

7. `calendarView.scrollingMode = .None`
No stopping. No Snapping. Only fluid scrolling.


## Deprecated delegate methods
Deprecated functions
```swift
func calendar(calendar : JTAppleCalendarView, sectionHeaderIdentifierForDate date: (startDate: NSDate, endDate: NSDate)) -> String?
func calendar(calendar : JTAppleCalendarView, sectionHeaderSizeForDate date: (startDate: NSDate, endDate: NSDate)) -> CGSize
func calendar(calendar : JTAppleCalendarView, isAboutToDisplaySectionHeader header: JTAppleHeaderView, date: (startDate: NSDate, endDate: NSDate), identifier: String)
```
Replacement functions
```swift
func calendar(calendar : JTAppleCalendarView, sectionHeaderIdentifierForDate dateRange: (start: NSDate, end: NSDate), belongingTo month: Int) -> String?
func calendar(calendar : JTAppleCalendarView, sectionHeaderSizeForDate dateRange: (start: NSDate, end: NSDate), belongingTo month: Int) -> CGSize
func calendar(calendar : JTAppleCalendarView, isAboutToDisplaySectionHeader header: JTAppleHeaderView, dateRange: (start: NSDate, end: NSDate), identifier: String)
```