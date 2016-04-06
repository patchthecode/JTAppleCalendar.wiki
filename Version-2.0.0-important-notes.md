1.  the following function has been changed ->

func calendar(calendar: JTAppleCalendarView, didSelectDate date: NSDate, cell: JTAppleDayCellView?, cellState: CellState)

The cell parameter is now an optional -> ?
Make sure this function is updated in your viewControllers else it wont be called.