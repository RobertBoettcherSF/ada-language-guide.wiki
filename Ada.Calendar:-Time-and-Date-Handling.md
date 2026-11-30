# Ada: **Ada.Calendar** – Time and Date Handling

---

## **Overview**

**`Ada.Calendar`** is Ada’s **standard package** for **time and date handling**, providing a **type-safe, portable, and precise** way to work with:

- **Points in time** (e.g., "now", "2026-08-02 14:30:00").
- **Time durations** (e.g., "5 minutes", "2 days").
- **Calendar dates** (year, month, day, hour, minute, second).
- **Time arithmetic** (e.g., adding a duration to a time point).
- **Time comparisons** (e.g., checking if one time is before another).

Unlike lower-level time libraries (e.g., C’s `time.h`), `Ada.Calendar` is **strongly typed** and **designed for safety and clarity**, with child packages for **formatting**, **time-zone offsets** and **day arithmetic** (`Ada.Calendar.Formatting`, `Ada.Calendar.Time_Zones`, `Ada.Calendar.Arithmetic`).

---

## **1. Why Use `Ada.Calendar`?**


| Feature          | Benefit                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| **Type Safety**  | Compile-time checks for time/date operations (e.g., cannot add a `Day_Number` to a `Month_Number`). |
| **Portability**  | Works consistently across platforms (Windows, Linux, embedded systems).                             |
| **Precision**    | Supports **sub-second precision** (via `Ada.Calendar.Formatting`).                                  |
| **Time Zones**   | Support for **UTC and local time** (via `Ada.Calendar.Time_Zones`).                                 |
| **Leap Seconds** | Handles **leap seconds** correctly (unlike many other languages).                                   |
| **Readability**  | Clear, human-readable APIs for date/time manipulation.                                              |


---

## **2. Core Types and Concepts**

### **Key Types**


| Type                  | Description                                          | Example                           |
| --------------------- | ---------------------------------------------------- | --------------------------------- |
| **`Time`**            | A **point in time** (private type).                  | `Clock` returns the current time. |
| **`Duration`**        | A span of time in **seconds** (fixed point).         | `3_600.0` (one hour)              |
| **`Day_Duration`**    | Seconds within a day (range: `0.0 .. 86_400.0`).     | `Seconds(Now)` = seconds since midnight |
| **`Year_Number`**     | A **year** (range: `1901..2399`).                    | `2026`                            |
| **`Month_Number`**    | A **month** (range: `1..12`).                        | `8` (August)                      |
| **`Day_Number`**      | A **day of the month** (range: `1..31`).             | `2`                               |
| **`Hour_Number`**     | An **hour** (range: `0..23`), in `Ada.Calendar.Formatting`. | `14`                       |
| **`Minute_Number`**   | A **minute** (range: `0..59`), in `Ada.Calendar.Formatting`. | `30`                      |
| **`Second_Number`**   | A **second** (range: `0..59`), in `Ada.Calendar.Formatting`. | `0`                       |
| **`Second_Duration`** | Fraction of a second (range: `0.0..1.0`), in `Ada.Calendar.Formatting`. | `0.5` (500 milliseconds) |


---

### **Epoch**

- Ada does **not** expose an epoch: `Time` is a private type, and the language only guarantees years **1901..2399**.
- To get numbers out of a `Time`, use `Split`, `Year`, `Month`, `Day` and `Seconds` (or the richer versions in `Ada.Calendar.Formatting`).

---

## **3. Getting the Current Time**

### **`Clock`**

Returns the **current time** (UTC or local, depending on the implementation).

```ada
with Ada.Calendar; use Ada.Calendar;

procedure Get_Current_Time is
   Now : Time := Clock;
begin
   null;  -- Use Now for time operations
end Get_Current_Time;
```

---

### **`Seconds` and `Day`**

There is no "duration since the epoch" function. `Seconds` gives the seconds since midnight and `Day` the day of the month:

```ada
Seconds_Since_Midnight : Day_Duration := Seconds(Now);
Day_Of_Month : Day_Number := Day(Now);
```

---

## **4. Time Arithmetic**

### **Adding/Subtracting Durations**

Use **`+` and `-`** to add/subtract a `Duration` (in seconds) to/from a `Time`:

```ada
with Ada.Calendar; use Ada.Calendar;

procedure Time_Arithmetic is
   Now : Time := Clock;
   One_Hour_Later : Time;
   One_Day_Ago : Time;
begin
   -- Add 1 hour (3600 seconds; Duration is measured in seconds)
   One_Hour_Later := Now + 3_600.0;

   -- Subtract 1 day (86 400 seconds)
   One_Day_Ago := Now - 86_400.0;
end Time_Arithmetic;
```

---

### **Minutes, hours and days**

Ada has no `Minutes(N)`/`Hours(N)`/`Days(N)` helpers. A `Duration` is a number of seconds, so declare named constants:


| Constant                                     | Value            |
| -------------------------------------------- | ---------------- |
| **`One_Minute : constant Duration := 60.0;`**    | 60 seconds       |
| **`One_Hour : constant Duration := 3_600.0;`**   | 3 600 seconds    |
| **`One_Day : constant Duration := 86_400.0;`**   | 86 400 seconds   |

For whole days, `Ada.Calendar.Arithmetic` also offers `Now + Day_Count'(1)`.


---

### **Example: Time Arithmetic**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Time_Arithmetic_Example is
   One_Minute : constant Duration := 60.0;
   One_Hour   : constant Duration := 60 * One_Minute;
   One_Day    : constant Duration := 24 * One_Hour;
   Now : Time := Clock;
   Future : Time;
   Past : Time;
begin
   -- Add 2 hours and 30 minutes
   Future := Now + 2 * One_Hour + 30 * One_Minute;

   -- Subtract 1 day and 12 hours
   Past := Now - One_Day - 12 * One_Hour;

   -- Print results (Image comes from Ada.Calendar.Formatting, shown in UTC)
   Put_Line("Now: " & Image(Now));
   Put_Line("Future: " & Image(Future));
   Put_Line("Past: " & Image(Past));
end Time_Arithmetic_Example;
```

---

## **5. Extracting Date and Time Components**

Use **`Split`** to break down a `Time` into its components (the hour/minute/second version lives in `Ada.Calendar.Formatting`):

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;

procedure Split_Time is
   Now : Time := Clock;
   Year : Year_Number;
   Month : Month_Number;
   Day : Day_Number;
   Hour : Hour_Number;
   Minute : Minute_Number;
   Second : Second_Number;
   Sub_Second : Second_Duration;
begin
   Split(
      Now,
      Year,
      Month,
      Day,
      Hour,
      Minute,
      Second,
      Sub_Second
   );

   -- Use Year, Month, Day, etc. (UTC unless you pass Time_Zone =>)
end Split_Time;
```

---

### **Example: Printing the Current Date**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Print_Current_Date is
   Now : Time := Clock;
   Year : Year_Number;
   Month : Month_Number;
   Day : Day_Number;
   Hour : Hour_Number;
   Minute : Minute_Number;
   Second : Second_Number;
   Sub_Second : Second_Duration;
begin
   Split(Now, Year, Month, Day, Hour, Minute, Second, Sub_Second);

   Put_Line(
      Year'Image & "-" &
      Month'Image & "-" &
      Day'Image & " " &
      Hour'Image & ":" &
      Minute'Image & ":" &
      Second'Image
   );
end Print_Current_Date;
```

**Output:**

```
 2026- 8- 2  14: 30: 0
```

---

## **6. Formatting and Parsing Time**

### **`Ada.Calendar.Formatting`**

Provides **formatted I/O** for `Time` values. This is the most common way to **print or parse dates/times**.

#### **Key Types**

- **`Time`**: Same as `Ada.Calendar.Time`.
- **`Day_Number`**: Same as `Ada.Calendar.Day_Number`.
- **`Year_Number`**, **`Month_Number`**, etc.: Same as in `Ada.Calendar`.

#### **Key Functions**


| Procedure       | Description                       | Example                                |
| --------------- | --------------------------------- | -------------------------------------- |
| **`Image`** (Time)     | `Time` to `"YYYY-MM-DD HH:MM:SS"` (UTC by default). | `S := Image(Now);`                     |
| **`Value`** (Time)     | Parse `"YYYY-MM-DD HH:MM:SS"` into a `Time`.      | `Now := Value("2026-08-02 14:30:00");` |
| **`Image`** (Duration) | `Duration` to `"HH:MM:SS"`.                        | `S := Image(Elapsed);`                 |
| **`Value`** (Duration) | Parse `"HH:MM:SS"` into a `Duration`.              | `D := Value("01:30:00");`              |


---

### **Example: Formatting Time as a String**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Format_Time is
   Now : Time := Clock;
   Formatted_Time : String := Image(Now);  -- "YYYY-MM-DD HH:MM:SS", UTC
begin
   Put_Line("Formatted time: " & Formatted_Time);
end Format_Time;
```

**Output:**

```
Formatted time: 2026-08-02 14:30:00
```

---

### **Custom Date/Time Formats**

Standard Ada only has the fixed format above. For custom formats, GNAT provides **`GNAT.Calendar.Time_IO`** (GNAT-specific, not portable):

```ada
with Ada.Calendar; use Ada.Calendar;
with GNAT.Calendar.Time_IO; use GNAT.Calendar.Time_IO;
with Ada.Text_IO; use Ada.Text_IO;

procedure Custom_Format is
   Now : Time := Clock;
begin
   -- Output with a picture string (GNU date style directives)
   Put_Line(Image(Now, "%Y-%m-%d %H:%M:%S"));
   Put_Line(Image(Now, "%d/%m/%Y"));

   -- Value accepts several fixed layouts, e.g. "dd mmm yyyy"
   declare
      Parsed_Time : Time := Value("02 Aug 2026");
   begin
      Put_Line(Image(Parsed_Time, ISO_Date));
   end;
end Custom_Format;
```

---

### **Format Specifiers**


| Specifier   | Description                      | Example  |
| ----------- | -------------------------------- | -------- |
| **`%Y`**  | 4-digit year                     | `2026`   |
| **`%y`**  | 2-digit year                     | `26`     |
| **`%m`**  | 2-digit month                    | `08`     |
| **`%d`**  | 2-digit day                      | `02`     |
| **`%H`**  | 2-digit hour (24-hour)           | `14`     |
| **`%M`**  | 2-digit minute                   | `30`     |
| **`%S`**  | 2-digit second                   | `00`     |
| **`%i`**  | Milliseconds                     | `123`    |
| **`%p`**  | AM/PM indicator                  | `PM`     |
| **`%A`**  | Day of the week (e.g., "Monday") | `Monday` |
| **`%B`**  | Month name (e.g., "August")      | `August` |

(These are `GNAT.Calendar.Time_IO` picture directives.)


---

### **Example: Parsing a Date String**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Parse_Date is
   Input : String := "2026-08-02 14:30:00";
   Parsed_Time : Time;
begin
   -- Parse the string into a Time
   Parsed_Time := Value(Input);

   -- Print the parsed time
   Put_Line("Parsed time: " & Image(Parsed_Time));
end Parse_Date;
```

---

## **7. Time Zones and UTC**

### **`Ada.Calendar.Time_Zones`** (Ada 2005+)

Provides the **offset between local time and UTC**. A `Time` is a single point in time; the time zone only matters when you split or format it.

#### **Key Types**

- **`Time_Offset`**: Offset from UTC in **minutes** (e.g., `60` for UTC+1).
- There is **no** named time-zone type: only the operating system's local zone is known.

#### **Key Functions**


| Function                | Description                                         | Example                                  |
| ----------------------- | --------------------------------------------------- | ---------------------------------------- |
| **`Local_Time_Offset`** | Local offset from UTC (minutes) at a given time.    | `Local_Time_Offset(Now)`                 |
| **`Formatting.Image`**  | Show a `Time` in a zone via its `Time_Zone` parameter. | `Image(Now, Time_Zone => Local_Time_Offset)` |


---

### **Example: UTC and Local Time**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Calendar.Time_Zones; use Ada.Calendar.Time_Zones;
with Ada.Text_IO; use Ada.Text_IO;

procedure UTC_Local_Time is
   Now    : Time := Clock;                 -- one point in time
   Offset : Time_Offset := Local_Time_Offset(Now);  -- minutes east of UTC
begin
   Put_Line("Local time: " & Image(Now, Time_Zone => Offset));
   Put_Line("UTC time: " & Image(Now));    -- Time_Zone defaults to 0 (UTC)
end UTC_Local_Time;
```

---

### **Daylight Saving Time (DST)**

- `Local_Time_Offset(Date)` already includes DST for the system's local zone.
- There is no `Is_DST` function, but you can compare the offset with the zone's standard offset:

```ada
-- On a machine set to Europe/Berlin: +60 minutes in winter, +120 in summer
if Local_Time_Offset(Now) = 120 then
   Put_Line("Daylight Saving Time is active.");
end if;
```

---

## **8. Time Differences and Durations**

### **Calculating Time Differences**

Subtract two `Time` values to get a `Duration` (in seconds):

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Time_Difference is
   Start : Time := Clock;
begin
   -- Simulate some work
   delay 1.0;  -- Delay for 1 second
   declare
      End_Time : Time := Clock;
      Difference : Duration := End_Time - Start;  -- in seconds
   begin
      Put_Line("Time difference: " & Duration'Image(Difference) & " seconds");
   end;
end Time_Difference;
```

---

### **Converting Durations**


| Conversion            | Description                         | Example                                 |
| --------------------- | ----------------------------------- | --------------------------------------- |
| **Type conversion**   | `Duration` is already in seconds.   | `Secs : Float := Float(Difference);`    |
| **`Formatting.Image`** | `Duration` to `"HH:MM:SS"`.        | `Image(Difference)`                     |
| **`Arithmetic.Difference`** | Whole days between two times. | `Difference(Later, Now, Days, Secs, Leaps);` |


---

### **Example: Human-Readable Duration**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Human_Readable_Duration is
   Start : Time := Clock;
begin
   -- Simulate some work
   delay 2.5;  -- Delay for 2.5 seconds
   declare
      End_Time : Time := Clock;
      Difference : Duration := End_Time - Start;
      Total_Seconds : Natural := Natural(Float'Truncation(Float(Difference)));
   begin
      Put_Line(
         "Duration: " &
         Integer'Image(Total_Seconds / 60) & " minutes and " &
         Integer'Image(Total_Seconds mod 60) & " seconds"
      );
   end;
end Human_Readable_Duration;
```

**Output:**

```
Duration:  0 minutes and  2 seconds
```

---

## **9. Comparing Times**

Use **`=`, `/=`, `<`, `<=`, `>`, `>=`** to compare `Time` values:

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Compare_Times is
   One_Hour : constant Duration := 3_600.0;
   Now : Time := Clock;
   Later : Time := Now + One_Hour;
   Earlier : Time := Now - One_Hour;
begin
   if Now < Later then
      Put_Line("Now is before Later.");
   end if;

   if Now > Earlier then
      Put_Line("Now is after Earlier.");
   end if;

   if Now = Now then
      Put_Line("Now is equal to Now.");
   end if;
end Compare_Times;
```

---

## **10. Time Attributes**

`Ada.Calendar` and `Ada.Calendar.Formatting` provide **functions** that pick parts out of a `Time` (they are functions, not attributes):


| Attribute              | Description                           | Example                              |
| ---------------------- | ------------------------------------- | ------------------------------------ |
| **`Year(Now)`**        | Year of `Now`.                        | `Year_Number := Year(Now);`          |
| **`Month(Now)`**       | Month of `Now`.                       | `Month_Number := Month(Now);`        |
| **`Day(Now)`**         | Day of `Now`.                         | `Day_Number := Day(Now);`            |
| **`Hour(Now)`**        | Hour of `Now` (`Formatting`).         | `Hour_Number := Hour(Now);`          |
| **`Minute(Now)`**      | Minute of `Now` (`Formatting`).       | `Minute_Number := Minute(Now);`      |
| **`Second(Now)`**      | Second of `Now` (`Formatting`).       | `Second_Number := Second(Now);`      |
| **`Sub_Second(Now)`**  | Fraction of a second (`Formatting`).  | `Second_Duration := Sub_Second(Now);` |
| **`Day_Of_Week(Now)`** | Day of the week, `Monday`..`Sunday` (`Formatting`). | `Day_Name := Day_Of_Week(Now);` |
| **`Day_In_Year(Now)`** | Day of the year, 1..366 (GNAT-specific `GNAT.Calendar`). | `D := GNAT.Calendar.Day_In_Year(Now);` |


---

### **Example: Day of the Week**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Day_Of_Week_Example is
   Now : Time := Clock;
   Days : array (Day_Name) of String(1..9) := (
      "Monday   ",
      "Tuesday  ",
      "Wednesday",
      "Thursday ",
      "Friday   ",
      "Saturday ",
      "Sunday   ");
begin
   Put_Line("Today is: " & Days(Day_Of_Week(Now)));
end Day_Of_Week_Example;
```

**Output:**

```
Today is: Sunday
```

---

## **11. Leap Years and Leap Seconds**

### **Leap Years**

Ada has no `Is_Leap_Year` function, but it is a one-line expression function:

```ada
function Is_Leap_Year (Y : Year_Number) return Boolean is
  (Y mod 4 = 0 and then (Y mod 100 /= 0 or else Y mod 400 = 0));

if Is_Leap_Year(2026) then
   Put_Line("2026 is a leap year.");
else
   Put_Line("2026 is not a leap year.");
end if;
```

---

### **Leap Seconds**

`Ada.Calendar.Formatting` has a `Leap_Second` parameter on `Split` and `Time_Of`, and `Ada.Calendar.Arithmetic.Difference` reports leap seconds. GNAT only counts leap seconds if the program is bound with leap-second support enabled (`gnatbind -y`).

---

## **12. Time Delays**

### **`delay` Statement**

Use the `delay` statement to pause execution for a **duration** in seconds (fractions such as `0.5` work without any extra package):

```ada
with Ada.Calendar; use Ada.Calendar;

procedure Delay_Example is
begin
   -- Delay for 1 second
   delay 1.0;

   -- Delay for 500 milliseconds
   delay 0.5;
end Delay_Example;
```

---

### **`delay until` Statement**

Pause execution until a **specific time**:

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Delay_Until_Example is
   Wake_Up_Time : Time := Clock + 10 * 60.0;  -- 10 minutes from now
begin
   Put_Line("Going to sleep...");
   delay until Wake_Up_Time;
   Put_Line("Woke up!");
end Delay_Until_Example;
```

---

## **13. Working with Dates**

### **Creating a Time from Date Components**

Use **`Time_Of`** to create a `Time` from year, month, day, etc. (the version with hours and minutes is in `Ada.Calendar.Formatting`):

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;

procedure Create_Time is
   Custom_Time : Time := Time_Of(
      Year    => 2026,
      Month   => 8,
      Day     => 2,
      Hour    => 14,
      Minute  => 30,
      Second  => 0,
      Sub_Second => 0.0);
begin
   null;  -- Use Custom_Time
end Create_Time;
```

---

### **Example: Countdown Timer**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Countdown_Timer is
   Target_Time : Time := Clock + 5 * 60.0;  -- 5 minutes from now
   Now : Time;
begin
   loop
      Now := Clock;
      if Now >= Target_Time then
         Put_Line("Time's up!");
         exit;
      end if;
      Put_Line("Time remaining: " & Image(Target_Time - Now));  -- "HH:MM:SS"
      delay 1.0;  -- Wait 1 second
   end loop;
end Countdown_Timer;
```

---

## **14. Time and Date Arithmetic**

### **Adding Months or Years**

`Ada.Calendar` does not directly support adding months or years (due to variable-length months and leap years). Instead, **split the time, modify the components, and recombine**:

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;

procedure Add_Month is
   Now : Time := Clock;
   Year : Year_Number;
   Month : Month_Number;
   Day : Day_Number;
   Hour : Hour_Number;
   Minute : Minute_Number;
   Second : Second_Number;
   Sub_Second : Second_Duration;
begin
   Split(Now, Year, Month, Day, Hour, Minute, Second, Sub_Second);

   -- Add 1 month
   if Month = 12 then
      Month := 1;
      Year := Year + 1;
   else
      Month := Month + 1;
   end if;

   -- Recombine into a Time (raises Time_Error for e.g. 31 April)
   Now := Time_Of(Year, Month, Day, Hour, Minute, Second, Sub_Second);
end Add_Month;
```

---

## **15. Best Practices**

### **✅ Do**

- **Use `Ada.Calendar` for all time/date operations** (avoid reinventing the wheel).
- **Handle time zones explicitly** (pass `Time_Zone =>` to `Formatting` routines; get the local offset from `Ada.Calendar.Time_Zones`).
- **Use `Formatting` for human-readable output** (avoid manual string formatting).
- **Validate dates** (e.g., check `Month` is 1-12, `Day` is valid for the month).
- **Use `delay until` for scheduling** (more precise than `delay` for specific times).
- **Account for leap seconds** if working with high-precision time (e.g., astronomy, networking).

### **❌ Avoid**

- **Assuming `Time` is an integer** (it is an opaque type; use `Split` or `Time_Of` for components).
- **Hand-rolled date strings** (use `Formatting.Image`, or `GNAT.Calendar.Time_IO` for custom formats).
- **Ignoring time zones** (always specify UTC or local time explicitly).
- **Using `delay` for long durations** (use `delay until` or a loop with shorter delays).
- **Assuming all years have 365 days** (use `Ada.Calendar.Arithmetic` for day counts).

---

## **16. Common Pitfalls**


| Issue                                     | Solution                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------ |
| **`Constraint_Error` on invalid dates**   | Validate dates before calling `Time_Of` (e.g., check `Month` is 1-12).   |
| **Time zone confusion**                   | `Formatting` defaults to UTC; pass `Time_Zone => Local_Time_Offset` for local time. |
| **Leap second mismatches**                | Use `Ada.Calendar`’s built-in support (avoid manual calculations).       |
| **Durations longer than a day**           | Use `Duration`, not `Day_Duration` (which stops at 86 400 seconds).      |
| **`delay` not precise enough**            | Use `Ada.Real_Time` for sub-second precision.                            |
| **Parsing fails with custom formats**     | `Formatting.Value` only accepts `"YYYY-MM-DD HH:MM:SS"`; use `GNAT.Calendar.Time_IO.Value` for other layouts. |


---

## **17. Example: Event Scheduler**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Text_IO; use Ada.Text_IO;

procedure Event_Scheduler is
   -- Define an event type
   type Event is record
      Name : Unbounded_String;
      At_Time : Time;
   end record;

   -- Array of events
   type Event_Array is array (1..10) of Event;
   Events : Event_Array;
   Event_Count : Integer := 0;

   -- Add an event
   procedure Add_Event (Name : String; T : Time) is
   begin
      Event_Count := Event_Count + 1;
      Events(Event_Count) := (Name => To_Unbounded_String(Name), At_Time => T);
   end Add_Event;

   -- Check and execute events
   procedure Check_Events is
      Now : Time := Clock;
   begin
      for I in 1..Event_Count loop
         if Now >= Events(I).At_Time then
            Put_Line("Event: " & To_String(Events(I).Name) & " at " & Image(Events(I).At_Time));
         end if;
      end loop;
   end Check_Events;

begin
   -- Add some events
   Add_Event("Meeting", Clock + 30 * 60.0);
   Add_Event("Lunch", Clock + 2 * 3_600.0);

   -- Check events
   Check_Events;

   -- Wait and check again
   delay 1.0;
   Check_Events;
end Event_Scheduler;
```

---

## **18. Example: Time Difference Calculator**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Time_Difference_Calculator is
   Start_Time, End_Time : Time;
   Difference : Duration;
   Total_Seconds : Natural;
begin
   -- Get start and end times from user
   Put("Enter start time (YYYY-MM-DD HH:MM:SS): ");
   Start_Time := Value(Get_Line);

   Put("Enter end time (YYYY-MM-DD HH:MM:SS): ");
   End_Time := Value(Get_Line);

   -- Calculate difference (end must be after start)
   Difference := End_Time - Start_Time;
   Total_Seconds := Natural(Difference);

   -- Print result
   Put_Line("Time difference: " & Image(Difference));  -- "HH:MM:SS"
   Put_Line(
      "Total: " &
      Integer'Image(Total_Seconds / 3600) & " hours, " &
      Integer'Image((Total_Seconds mod 3600) / 60) & " minutes, " &
      Integer'Image(Total_Seconds mod 60) & " seconds"
   );
end Time_Difference_Calculator;
```

---

## **19. Example: Recurring Event**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Recurring_Event is
   -- Every 3 days (Duration is in seconds)
   Interval : Duration := 3 * 86_400.0;
   Next_Event : Time := Clock + Interval;
begin
   loop
      Put_Line("Event triggered at " & Image(Clock));
      delay until Next_Event;
      Next_Event := Next_Event + Interval;
   end loop;
end Recurring_Event;
```

---

## **20. Performance Considerations**

- **`Clock` is efficient**: Calling `Clock` is typically a **constant-time operation** (O(1)).
- **Time arithmetic is fast**: Adding/subtracting durations is **O(1)**.
- **Formatting/parsing is slower**: Use `Image` and `Value` sparingly in performance-critical code.
- **Avoid busy-waiting**: Use `delay until` instead of loops with `delay` for scheduling.

---

## **21. Comparison with Other Languages**


| Feature           | Ada (`Calendar`) | C (`time.h`)          | C++ (`<chrono>`) | Java (`java.time`) | Python (`datetime`) |
| ----------------- | ---------------- | --------------------- | ---------------- | ------------------ | ------------------- |
| **Type Safety**   | ✅ Compile-time   | ❌ Runtime             | ⚠️ Partial       | ✅ Compile-time     | ❌ Runtime           |
| **Leap Seconds**  | ✅ Supported      | ❌ No                  | ❌ No             | ❌ No               | ❌ No                |
| **Time Zones**    | ✅ (Ada 2012+)    | ❌ Manual              | ⚠️ Partial       | ✅ Built-in         | ✅ Built-in          |
| **Precision**     | ✅ Sub-second     | ⚠️ Seconds            | ✅ High           | ✅ High             | ✅ High              |
| **Portability**   | ✅ High           | ⚠️ Platform-dependent | ✅ High           | ✅ High             | ✅ High              |
| **Ease of Use**   | ✅ Simple API     | ❌ Low-level           | ⚠️ Complex       | ✅ High             | ✅ High              |
| **Formatted I/O** | ✅ Built-in       | ❌ Manual              | ⚠️ Partial       | ✅ Built-in         | ✅ Built-in          |


---

## **22. Further Reading**

- [Ada Reference Manual (ARM) - Calendar](https://www.ada-auth.org/standards/22rm/html/RM-D-9.html)
- [AdaCore: Calendar Documentation](https://docs.adacore.com/live/wave/docs/html/lrm_ugn/html/lrm_ugn/calendar.html)
- [Learn Ada: Time and Date Handling](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#time-and-date-handling)
- [GNAT User’s Guide: Calendar](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html#calendar)
- [Ada 95 Rationale: Calendar](http://www.ada-auth.org/standards/95rat/html/RAT-9.html)
- [Wikipedia: Proleptic Gregorian Calendar](https://en.wikipedia.org/wiki/Proleptic_Gregorian_calendar) (Ada’s epoch)

---

## **23. FAQ**

### **Q: How do I get the current time in UTC?**

A: `Clock` has no zone of its own; `Ada.Calendar.Formatting.Image(Clock)` shows it in UTC because `Time_Zone` defaults to `0`.

### **Q: How do I convert a `Time` to a Unix timestamp?**

A: Unix timestamps count seconds since **1970-01-01 00:00:00 UTC**. Use:

```ada
Unix_Epoch : constant Time := Ada.Calendar.Formatting.Time_Of(1970, 1, 1, 0, 0, 0);  -- UTC
Unix_Timestamp : Duration := Now - Unix_Epoch;  -- seconds
```

### **Q: How do I check if a year is a leap year?**

A: There is no built-in; use `Y mod 4 = 0 and then (Y mod 100 /= 0 or else Y mod 400 = 0)`.

### **Q: How do I get the day of the week for a date?**

A: Use `Ada.Calendar.Formatting.Day_Of_Week(Time)`. It returns a `Day_Name` (`Monday` .. `Sunday`).

### **Q: How do I add a month to a date?**

A: Split the time, increment the month, handle overflow, and recombine with `Time_Of`.

### **Q: How do I format a `Time` as "DD/MM/YYYY"?**

A: Use GNAT's `GNAT.Calendar.Time_IO` (standard `Formatting.Image` has one fixed format):

```ada
Put_Line(GNAT.Calendar.Time_IO.Image(Now, "%d/%m/%Y"));
```

### **Q: How do I parse a date string like "2026-08-02"?**

A: Use `Value` from `Ada.Calendar.Formatting` (it needs the time part too):

```ada
Parsed_Time := Ada.Calendar.Formatting.Value("2026-08-02 00:00:00");
```

### **Q: How do I handle time zones in Ada?**

A: Use `Ada.Calendar.Time_Zones` (Ada 2005+) together with the `Time_Zone` parameter of `Formatting`. Example:

```ada
Offset := Ada.Calendar.Time_Zones.Local_Time_Offset;  -- minutes east of UTC
Put_Line(Ada.Calendar.Formatting.Image(Clock, Time_Zone => Offset));  -- local
Put_Line(Ada.Calendar.Formatting.Image(Clock));                       -- UTC
```

### **Q: How do I measure elapsed time?**

A: Subtract two `Time` values:

```ada
Start : Time := Clock;
-- ...
End_Time : Time := Clock;
Elapsed : Duration := End_Time - Start;  -- seconds
```

### **Q: How do I pause execution for 1 second?**

A: Use `delay 1.0;` (fractions such as `delay 0.25;` also work).

### **Q: Can I use `Ada.Calendar` in real-time systems?**

A: Yes, but for **high-precision timing** (e.g., microseconds), use `Ada.Real_Time` instead.

---

## **24. Summary**


| Concept               | Description                                              |
| --------------------- | -------------------------------------------------------- |
| **`Time`**            | A point in time (opaque type).                           |
| **`Clock`**           | Get the current time.                                    |
| **`Split`**           | Break a `Time` into components (year, month, day, etc.). |
| **`Time_Of`**         | Create a `Time` from components.                         |
| **`Duration`**        | Span of time in seconds (`Day_Duration`: 0 .. 86 400 s). |
| **`Second_Duration`** | Fraction of a second (`Formatting`).                     |
| **`Formatting`**      | Format and parse `Time` as strings.                      |
| **`Time_Zones`**      | Local offset from UTC (Ada 2005+).                       |
| **`delay`**           | Pause execution for a duration.                          |
| **`delay until`**     | Pause execution until a specific time.                   |
| **Leap years**        | No built-in; one-line expression function.               |
| **`Day_Of_Week`**     | Day of the week as `Day_Name` (`Formatting`).            |


---

> **💬 Discussion**:  
> How do you currently handle time and dates in your Ada projects? Are there specific challenges (e.g., time zones, scheduling) you’d like to address with `Ada.Calendar`?