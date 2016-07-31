###Quick tutorial - How to setup the calendar
**Note**: If at any point in this tutorial, you believe that you have already grasped the concept, then you can drop out at any time 👍 

________________

JTAppleCalendar is similar to setting up a UITableView with a custom cell.
![Calendar Overview](https://github.com/patchthecode/JTAppleCalendar/blob/master/Images/CalendarArchitecture.png)


There are two parts
##### 1. The cell
---
Like a UITableView, the cell has 2 parts. 

* First let's create a new xib file. I'll call mine *CellView.xib*. I will setup the bare minimum; a single `UILabel` to show the date. It will be centered with Autolayout constraints. 

> Do you need more views setup on your cell like: dots, animated selection view, custom images etc? No problem. Design the cell however you want. This repository has sample code which demonstrates how you can do this easily. Cells can also be created via classes instead of XIBs.


![CellView](https://github.com/patchthecode/JTAppleCalendar/blob/master/Images/cellXib.png)


* Second , create a custom class for the xib. The new class must be a subclass of `JTAppleDayCellView`. I called mine *CellView.swift*.  Inside the class setup the following:

```swift
    import JTAppleCalendar 
    class CellView: JTAppleDayCellView {
        @IBOutlet var dayLabel: UILabel!
    }
```

* Finally head back to your *cellView.xib* file and make the outlet connections.
- First,  select the view for the cell
- Second, click on the identity inspector
- Third, change the name of the class to one you just created: *CellView*
- Then connect your UILabel to your `dayLabel` outlet

![Instructions](https://github.com/patchthecode/JTAppleCalendar/blob/master/Images/setupInstructions.png)

##### 2. The calendarView
---
* This step is easy. Go to your Storyboard and add a `UIView` to it. 
Then, using the same procedure like you did above for the `CellView.xib` diagram above, Set the subclass of this UIView to be `JTAppleCalendarView`. Then setup an outlet for it to your viewController. I called my outlet `calendarView`. 

```swift
class ViewController: UIViewController {
    @IBOutlet weak var calendarView: JTAppleCalendarView!
.....
.....
```

You can also setup your autolayout constrainst for the calendar view at this point.


##### Whats next?
Similar to UITableView protocols, your viewController has to conform to 2 protocols for it to work

* JTAppleCalendarViewDataSource

```swift
    // This method is required. You provide a startDate, endDate, and a calendar configured to your liking.
    func configureCalendar(calendar: JTAppleCalendarView) -> (startDate: NSDate, endDate: NSDate, numberOfRows: Int, calendar: NSCalendar)
```

* JTAppleCalendarViewDelegate

```swift
    // These methods are optional.
    // I tried to keep them as close to UITableView protocols as possible to keep them self descriptive
    func calendar(calendar : JTAppleCalendarView, canSelectDate date : NSDate, cell: JTAppleDayCellView, cellState: CellState)->Bool
    func calendar(calendar : JTAppleCalendarView, canDeselectDate date : NSDate, cell: JTAppleDayCellView, cellState: CellState)->Bool
    func calendar(calendar : JTAppleCalendarView, didSelectDate date : NSDate, cell: JTAppleDayCellView?, cellState: CellState)
    func calendar(calendar : JTAppleCalendarView, didDeselectDate date : NSDate, cell: JTAppleDayCellView?, cellState: CellState)
    func calendar(calendar : JTAppleCalendarView, didScrollToDateSegmentStartingWithdate startDate: NSDate, endingWithDate endDate: NSDate)
    func calendar(calendar : JTAppleCalendarView, isAboutToDisplayCell cell: JTAppleDayCellView, date:NSDate, cellState: CellState)
    func calendar(calendar : JTAppleCalendarView, isAboutToDisplaySectionHeader header: JTAppleHeaderView, date: (startDate: NSDate, endDate: NSDate), identifier: String)
    func calendar(calendar : JTAppleCalendarView, sectionHeaderIdentifierForDate date: (startDate: NSDate, endDate: NSDate)) -> String?
    func calendar(calendar : JTAppleCalendarView, sectionHeaderSizeForDate date: (startDate: NSDate, endDate: NSDate)) -> CGSize
```


##### Setting up the delegate methods
Lets setup the delegate methods in your viewController. I have called my viewController simply `ViewController`. Also, I prefer setting up my protocols on my controllers using extensions to keep my code neat, but you can put it where ever youre accustomed to. This function needs 4 variables returned. 
- Start boundary date 
- End boundary date 
- The number of rows per month you want displayed
- Calendar which you should configure to the time zone of your liking.

Paste the following code in your project.

```swift
extension ViewController: JTAppleCalendarViewDataSource, JTAppleCalendarViewDelegate  {
    // Setting up manditory protocol method 
    func configureCalendar(calendar: JTAppleCalendarView) -> (startDate: NSDate, endDate: NSDate, numberOfRows: Int, calendar: NSCalendar) {
        // You can set your date using NSDate() or NSDateFormatter. Your choice.
        let formatter = NSDateFormatter()
        formatter.dateFormat = "yyyy MM dd"

        let firstDate = formatter.dateFromString("2016 01 05") 
        let secondDate = NSDate()
        let numberOfRows = 6
        let aCalendar = NSCalendar.currentCalendar() // Properly configure your calendar to your time zone here
        
        return (startDate: firstDate!, endDate: secondDate, numberOfRows: numberOfRows, calendar: aCalendar)
    }
}
```

Now that JTAppleCalendar knows its `startDate`, `endDate`, `numberOfRows` and `calendarFormat`, Let's setup up the protocol method to allow us to see the beautiful date cells we have designed earlier.

Just like UITableViewCell is about to be displayed on a tableView protocol method, so is this JTAppleDayCellView about to be displayed. We will now apply some custom configuration to our cell before it is displayed on screen. Add the following code to your extension. 

```swift
    func calendar(calendar: JTAppleCalendarView, isAboutToDisplayCell cell: JTAppleDayCellView, date: NSDate, cellState: CellState) {
        (cell as! CellView).setupCellBeforeDisplay(cellState, date: date)
    }
```

Now you have not declared the function `setupCellBeforeDisplay:date:` on your custom CellView class as yet, so let's head over to that class and implement it. Setup the following code shown below.

```swift
    import JTAppleCalendar

    class CellView: JTAppleDayCellView {
        @IBOutlet var dayLabel: UILabel!
            var normalDayColor = UIColor.blackColor()
            var weekendDayColor = UIColor.grayColor()


            func setupCellBeforeDisplay(cellState: CellState, date: NSDate) {
                // Setup Cell text
                dayLabel.text =  cellState.text

                // Setup text color
                configureTextColor(cellState)
            }

            func configureTextColor(cellState: CellState) {
                if cellState.dateBelongsTo == .ThisMonth {
                    dayLabel.textColor = normalDayColor
                } else {
                    dayLabel.textColor = weekendDayColor
            }
        }
    }
```

Your cell now has the ability to display text and color based on which day of the week it is. One final thing needs to be done. The Calender does not have its delegate and datasource setup.  Head to your `ViewController` class, and add following code:


```swift
    @IBOutlet weak var calendarView: JTAppleCalendarView! // Don't forget to hook up the outlet to your calendarView on Storyboard
    override func viewDidLoad() {
        super.viewDidLoad()
            self.calendarView.dataSource = self
            self.calendarView.delegate = self
            self.calendarView.registerCellViewXib(fileName: "CellView")
    }
```

#### Completed! Where to go from here?
---

Well if you followed this tutorial exactly, then your calendar should look like this.
![Unimpreessinve](https://github.com/patchthecode/JTAppleCalendar/blob/master/Images/unimpressiveCal.png)

Pretty unimpressive... :/ 
Since I am not that great of a designer yet, I will copy what one of the users of this framework has done with this calendar control [here](https://github.com/patchthecode/JTAppleCalendar/issues/2). Click on that link and scroll down till you see the purple calendar. That's the one we'll attempt to make.

#### Setting up the color 
___
Let's cheat a bit. Paste this code anywhere in your project. I'll put it in the CellView.swift file.
```swift
// Paste the code outside of the CellView class
class CellView: JTAppleDayCellView {
...
...
}

extension UIColor {
    convenience init(colorWithHexValue value: Int, alpha:CGFloat = 1.0){
        self.init(
            red: CGFloat((value & 0xFF0000) >> 16) / 255.0,
            green: CGFloat((value & 0x00FF00) >> 8) / 255.0,
            blue: CGFloat(value & 0x0000FF) / 255.0,
            alpha: alpha
        )
    }
}
```
This code allows us to create UIColors from Hex codes. 

Head over to your CellView.xib and change the cell background color to: #3A284C on interface builder. This is a dark color, so head over to the CellView.swift file you created earlier and change this line `var normalDayColor = UIColor.blackColor()` to this line `var normalDayColor = UIColor(colorWithHexValue: 0xECEAED)` to brighten it up a bit. And change this line `var weekendDayColor = UIColor.grayColor()` to this `var weekendDayColor = UIColor(colorWithHexValue: 0x574865)`. 

> Note: This is not the most efficient code. You do not want to be creating a new UIColor instance every time right? Cache this where necessary.

Your calendar will now look like this: 

![Almost complete](https://github.com/patchthecode/JTAppleCalendar/blob/master/Images/almostCompleteCal.png)

Lets get rid of the white spaces. By default, the calendar has a cell inset of 3,3. I may change this to 0,0 if enough of you complain. Head to you viewController.swift file and add this line of code in your viewDidLoad()

```swift
    override func viewDidLoad() {
        super.viewDidLoad()
            self.calendarView.dataSource = self
            self.calendarView.delegate = self
            self.calendarView.registerCellViewXib(fileName: "CellView")

            // Add this new line
            calendarView.cellInset = CGPoint(x: 0, y: 0)               // default is (3,3)
    }

```
Your calendar will now look like this:

![completed calendar](https://github.com/patchthecode/JTAppleCalendar/blob/master/Images/completeCal.png)

Ok.. tutorial over.. I'm tired. If any of you want to create a better tutorial for me or complete this one feel free to do so. The next steps would be to implement your click delegates etc etc. Building this calendar is very similar to a UITableView. Enjoy.

Create all the other views on your xib that you need. Dots view, customWhatEverView etc. Then create the functionality of it just like you did in the example above.
If you're really out of ideas, using the same procedure above, why not try to create a background circular shaped SelectedView to appear when ever you tap on a date cell? You can also download the example project on Github and see the possibilities.