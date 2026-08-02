# Ada: **Ada.Calendar** – Time and Date Handling

---

## **Overview**

**`Ada.Calendar`** is Ada’s **standard package** for **time and date handling**, providing a **type-safe, portable, and precise** way to work with:

- **Points in time** (e.g., "now", "2026-08-02 14:30:00").
- **Time durations** (e.g., "5 minutes", "2 days").
- **Calendar dates** (year, month, day, hour, minute, second).
- **Time arithmetic** (e.g., adding a duration to a time point).
- **Time comparisons** (e.g., checking if one time is before another).

Unlike lower-level time libraries (e.g., C’s `time.h`), `Ada.Calendar` is **strongly typed** and **designed for safety and clarity**, with built-in support for **leap seconds, time zones, and daylight saving time** (via child packages).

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
| **`Time`**            | A **point in time** (e.g., "2026-08-02 14:30:00").   | `Clock` returns the current time. |
| **`Day_Number`**      | Number of **days since the Ada epoch** (0001-01-01). | `Day_Number(Time)`                |
| **`Day_Duration`**    | A **duration in days** (can be fractional).          | `Seconds(60) = 1.0/86_400`        |
| **`Year_Number`**     | A **year** (range: `1..9999`).                       | `2026`                            |
| **`Month_Number`**    | A **month** (range: `1..12`).                        | `8` (August)                      |
| **`Day_Number`**      | A **day of the month** (range: `1..31`).             | `2`                               |
| **`Hour_Number`**     | An **hour** (range: `0..23`).                        | `14`                              |
| **`Minute_Number`**   | A **minute** (range: `0..59`).                       | `30`                              |
| **`Second_Number`**   | A **second** (range: `0..59`).                       | `0`                               |
| **`Second_Duration`** | A **duration in seconds** (can be fractional).       | `0.5` (500 milliseconds)          |


---

### **Epoch**

- Ada’s **epoch** is **0001-01-01 00:00:00 UTC** (proleptic Gregorian calendar).
- `Time` values are **relative to the epoch** (e.g., `Clock` returns the current time as a `Time` offset from the epoch).

---

## **3. Getting the Current Time**

### **`Clock`**

Returns the **current time** (UTC or local, depending on the implementation).

```ada
with Ada.Calendar; use Ada.Calendar;

procedure Get_Current_Time is
   Now : Time := Clock;
begin
   -- Use Now for time operations
end Get_Current_Time;
```

---

### **`To_Duration` and `To_Day_Duration`**

Convert a `Time` to a duration since the epoch:

```ada
Duration_Since_Epoch : Day_Duration := To_Duration(Now);
Days_Since_Epoch : Day_Number := To_Day_Duration(Now);
```

---

## **4. Time Arithmetic**

### **Adding/Subtracting Durations**

Use **`+` and `-`** to add/subtract durations from a `Time`:

```ada
with Ada.Calendar; use Ada.Calendar;

procedure Time_Arithmetic is
   Now : Time := Clock;
   One_Hour_Later : Time;
   One_Day_Ago : Time;
begin
   -- Add 1 hour (3600 seconds)
   One_Hour_Later := Now + Seconds(3600);

   -- Subtract 1 day
   One_Day_Ago := Now - Day_Duration(1);
end Time_Arithmetic;
```

---

### **`Seconds`, `Minutes`, `Hours`, `Days`**

Helper functions to create durations:


| Function         | Description              | Example                    |
| ---------------- | ------------------------ | -------------------------- |
| **`Seconds(N)`** | Duration of `N` seconds. | `Seconds(60) = 1.0/86_400` |
| **`Minutes(N)`** | Duration of `N` minutes. | `Minutes(60) = 1.0/1440`   |
| **`Hours(N)`**   | Duration of `N` hours.   | `Hours(24) = 1.0`          |
| **`Days(N)`**    | Duration of `N` days.    | `Days(1) = 1.0`            |


---

### **Example: Time Arithmetic**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Time_Arithmetic_Example is
   Now : Time := Clock;
   Future : Time;
   Past : Time;
begin
   -- Add 2 hours and 30 minutes
   Future := Now + Hours(2) + Minutes(30);

   -- Subtract 1 day and 12 hours
   Past := Now - Days(1) - Hours(12);

   -- Print results (requires Ada.Calendar.Formatting)
   Put_Line("Now: " & To_String(Now));
   Put_Line("Future: " & To_String(Future));
   Put_Line("Past: " & To_String(Past));
end Time_Arithmetic_Example;
```

---

## **5. Extracting Date and Time Components**

Use **`Split`** to break down a `Time` into its components:

```ada
with Ada.Calendar; use Ada.Calendar;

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

   -- Use Year, Month, Day, etc.
end Split_Time;
```

---

### **Example: Printing the Current Date**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Print_Current_Date is
   Now : Time := Clock;
   Year : Year_Number;
   Month : Month_Number;
   Day : Day_Number;
   Hour : Hour_Number;
   Minute : Minute_Number;
   Second : Second_Number;
begin
   Split(Now, Year, Month, Day, Hour, Minute, Second);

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
 2026- 8- 2  14:30: 0
```

---

## **6. Formatting and Parsing Time**

### **`Ada.Calendar.Formatting`**

Provides **formatted I/O** for `Time` values. This is the most common way to **print or parse dates/times**.

#### **Key Types**

- **`Time`**: Same as `Ada.Calendar.Time`.
- **`Day_Number`**: Same as `Ada.Calendar.Day_Number`.
- **`Year_Number`**, **`Month_Number`**, etc.: Same as in `Ada.Calendar`.

#### **Key Procedures**


| Procedure       | Description                       | Example                                |
| --------------- | --------------------------------- | -------------------------------------- |
| **`Put`**       | Write a `Time` to a file/string.  | `Put(File, Now);`                      |
| **`Get`**       | Read a `Time` from a file/string. | `Get(File, Now);`                      |
| **`To_String`** | Convert `Time` to a `String`.     | `S := To_String(Now);`                 |
| **`Value`**     | Parse a `String` into a `Time`.   | `Now := Value("2026-08-02 14:30:00");` |


---

### **Example: Formatting Time as a String**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Format_Time is
   Now : Time := Clock;
   Formatted_Time : String := To_String(Now);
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

Use **`Set_Output_Format`** and **`Set_Input_Format`** to customize the format:

```ada
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;

procedure Custom_Format is
   Now : Time := Clock;
begin
   -- Set output format to "YYYY-MM-DD HH:MI:SS"
   Set_Output_Format("YYYY-MM-DD HH:MI:SS");
   Put_Line(To_String(Now));

   -- Set input format to parse "DD/MM/YYYY"
   Set_Input_Format("DD/MM/YYYY");
   declare
      Parsed_Time : Time := Value("02/08/2026");
   begin
      Put_Line(To_String(Parsed_Time));
   end;
end Custom_Format;
```

---

### **Format Specifiers**


| Specifier   | Description                      | Example  |
| ----------- | -------------------------------- | -------- |
| **`YYYY`**  | 4-digit year                     | `2026`   |
| **`YY`**    | 2-digit year                     | `26`     |
| **`MM`**    | 2-digit month                    | `08`     |
| **`DD`**    | 2-digit day                      | `02`     |
| **`HH`**    | 2-digit hour (24-hour)           | `14`     |
| **`MI`**    | 2-digit minute                   | `30`     |
| **`SS`**    | 2-digit second                   | `00`     |
| **`MS`**    | Milliseconds                     | `123`    |
| **`AM/PM`** | Meridian indicator               | `PM`     |
| **`Day`**   | Day of the week (e.g., "Monday") | `Monday` |
| **`Month`** | Month name (e.g., "August")      | `August` |


---

### **Example: Parsing a Date String**

```ada
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Parse_Date is
   Input : String := "2026-08-02 14:30:00";
   Parsed_Time : Time;
begin
   -- Parse the string into a Time
   Parsed_Time := Value(Input);

   -- Print the parsed time
   Put_Line("Parsed time: " & To_String(Parsed_Time));
end Parse_Date;
```

---

## **7. Time Zones and UTC**

### **`Ada.Calendar.Time_Zones`** (Ada 2012+)

Provides support for **time zones** and **UTC/local time conversions**.

#### **Key Types**

- **`Time_Offset`**: Offset from UTC in **seconds** (e.g., `+3600` for UTC+1).
- **`Time_Zone`**: A time zone identifier (e.g., `"UTC"`, `"Europe/Berlin"`).

#### **Key Functions**


| Function          | Description                         | Example                        |
| ----------------- | ----------------------------------- | ------------------------------ |
| **`UTC_Time`**    | Convert a local `Time` to UTC.      | `UTC_Time(Now)`                |
| **`Local_Time`**  | Convert a UTC `Time` to local time. | `Local_Time(UTC_Time(Now))`    |
| **`Time_Offset`** | Get the offset for a time zone.     | `Time_Offset("Europe/Berlin")` |


---

### **Example: UTC and Local Time**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Time_Zones; use Ada.Calendar.Time_Zones;
with Ada.Text_IO; use Ada.Text_IO;

procedure UTC_Local_Time is
   Now : Time := Clock;  -- Local time
   UTC_Now : Time := UTC_Time(Now);
begin
   Put_Line("Local time: " & To_String(Now));
   Put_Line("UTC time: " & To_String(UTC_Now));
end UTC_Local_Time;
```

---

### **Daylight Saving Time (DST)**

- `Ada.Calendar.Time_Zones` **automatically handles DST** for time zones that observe it.
- Use **`Is_DST`** to check if a time is in DST:

```ada
if Is_DST(Now, "Europe/Berlin") then
   Put_Line("Daylight Saving Time is active.");
end if;
```

---

## **8. Time Differences and Durations**

### **Calculating Time Differences**

Subtract two `Time` values to get a `Day_Duration`:

```ada
with Ada.Calendar; use Ada.Calendar;

procedure Time_Difference is
   Start : Time := Clock;
   -- Simulate some work
   delay 1.0;  -- Delay for 1 second (requires Ada.Real_Time)
   End_Time : Time := Clock;
   Difference : Day_Duration := End_Time - Start;
begin
   Put_Line("Time difference: " & Day_Duration'Image(Difference) & " days");
end Time_Difference;
```

---

### **Converting Durations**


| Conversion            | Description                         | Example                                 |
| --------------------- | ----------------------------------- | --------------------------------------- |
| **`To_Seconds`**      | Convert `Day_Duration` to seconds.  | `Seconds := To_Seconds(Difference);`    |
| **`To_Duration`**     | Convert seconds to `Day_Duration`.  | `Duration := To_Duration(Seconds(60));` |
| **`To_Day_Duration`** | Convert `Time` to days since epoch. | `Days := To_Day_Duration(Now);`         |


---

### **Example: Human-Readable Duration**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Human_Readable_Duration is
   Start : Time := Clock;
   -- Simulate some work
   delay 2.5;  -- Delay for 2.5 seconds
   End_Time : Time := Clock;
   Difference : Day_Duration := End_Time - Start;
   Total_Seconds : Second_Duration := To_Seconds(Difference);
begin
   Put_Line(
      "Duration: " &
      Integer'Image(Integer(Total_Seconds / 60)) & " minutes and " &
      Integer'Image(Integer(Total_Seconds mod 60)) & " seconds"
   );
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

procedure Compare_Times is
   Now : Time := Clock;
   Later : Time := Now + Hours(1);
   Earlier : Time := Now - Hours(1);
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

`Ada.Calendar` provides **attributes** for `Time` values:


| Attribute              | Description                           | Example                              |
| ---------------------- | ------------------------------------- | ------------------------------------ |
| **`Year(Now)`**        | Year of `Now`.                        | `Year_Number := Year(Now);`          |
| **`Month(Now)`**       | Month of `Now`.                       | `Month_Number := Month(Now);`        |
| **`Day(Now)`**         | Day of `Now`.                         | `Day_Number := Day(Now);`            |
| **`Hour(Now)`**        | Hour of `Now`.                        | `Hour_Number := Hour(Now);`          |
| **`Minute(Now)`**      | Minute of `Now`.                      | `Minute_Number := Minute(Now);`      |
| **`Second(Now)`**      | Second of `Now`.                      | `Second_Number := Second(Now);`      |
| **`Subsecond(Now)`**   | Subsecond of `Now`.                   | `Second_Duration := Subsecond(Now);` |
| **`Day_Of_Week(Now)`** | Day of the week (1=Monday, 7=Sunday). | `Day_Number := Day_Of_Week(Now);`    |
| **`Day_Of_Year(Now)`** | Day of the year (1-365/366).          | `Day_Number := Day_Of_Year(Now);`    |


---

### **Example: Day of the Week**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Day_Of_Week_Example is
   Now : Time := Clock;
   Days : array (1..7) of String(1..9) := (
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

Use **`Is_Leap_Year`** to check if a year is a leap year:

```ada
if Is_Leap_Year(2026) then
   Put_Line("2026 is a leap year.");
else
   Put_Line("2026 is not a leap year.");
end if;
```

---

### **Leap Seconds**

Ada’s `Time` type **supports leap seconds** (unlike many other languages). Leap seconds are automatically handled by `Ada.Calendar` when:

- Reading time from external sources (e.g., NTP).
- Performing time arithmetic (e.g., adding durations).

---

## **12. Time Delays**

### **`delay` Statement**

Use the `delay` statement to pause execution for a **duration** (requires `Ada.Real_Time` for sub-second precision):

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

procedure Delay_Until_Example is
   Wake_Up_Time : Time := Clock + Minutes(10);
begin
   Put_Line("Going to sleep...");
   delay until Wake_Up_Time;
   Put_Line("Woke up!");
end Delay_Until_Example;
```

---

## **13. Working with Dates**

### **Creating a Time from Date Components**

Use **`Time_Of`** to create a `Time` from year, month, day, etc.:

```ada
with Ada.Calendar; use Ada.Calendar;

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
   -- Use Custom_Time
end Create_Time;
```

---

### **Example: Countdown Timer**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Countdown_Timer is
   Target_Time : Time := Clock + Minutes(5);  -- 5 minutes from now
   Now : Time;
begin
   loop
      Now := Clock;
      if Now >= Target_Time then
         Put_Line("Time's up!");
         exit;
      end if;
      Put_Line("Time remaining: " & To_Duration_String(Target_Time - Now));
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
   Month := Month + 1;
   if Month > 12 then
      Month := 1;
      Year := Year + 1;
   end if;

   -- Recombine into a Time
   Now := Time_Of(Year, Month, Day, Hour, Minute, Second, Sub_Second);
end Add_Month;
```

---

## **15. Best Practices**

### **✅ Do**

- **Use `Ada.Calendar` for all time/date operations** (avoid reinventing the wheel).
- **Handle time zones explicitly** (use `Ada.Calendar.Time_Zones` for UTC/local conversions).
- **Use `Formatting` for human-readable output** (avoid manual string formatting).
- **Validate dates** (e.g., check `Month` is 1-12, `Day` is valid for the month).
- **Use `delay until` for scheduling** (more precise than `delay` for specific times).
- **Account for leap seconds** if working with high-precision time (e.g., astronomy, networking).

### **❌ Avoid**

- **Assuming `Time` is an integer** (it is an opaque type; use `Split` or `Time_Of` for components).
- **Hardcoding time formats** (use `Set_Output_Format`/`Set_Input_Format`).
- **Ignoring time zones** (always specify UTC or local time explicitly).
- **Using `delay` for long durations** (use `delay until` or a loop with shorter delays).
- **Assuming all years have 365 days** (use `Is_Leap_Year` and `Day_Of_Year`).

---

## **16. Common Pitfalls**


| Issue                                     | Solution                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------ |
| **`Constraint_Error` on invalid dates**   | Validate dates before calling `Time_Of` (e.g., check `Month` is 1-12).   |
| **Time zone confusion**                   | Use `UTC_Time` and `Local_Time` explicitly.                              |
| **Leap second mismatches**                | Use `Ada.Calendar`’s built-in support (avoid manual calculations).       |
| **Floating-point precision in durations** | Use `Day_Duration` for days and `Second_Duration` for sub-day durations. |
| **`delay` not precise enough**            | Use `Ada.Real_Time` for sub-second precision.                            |
| **Parsing fails with custom formats**     | Ensure the input string matches the format set by `Set_Input_Format`.    |


---

## **17. Example: Event Scheduler**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Text_IO; use Ada.Text_IO;

procedure Event_Scheduler is
   -- Define an event type
   type Event is record
      Name : String(1..50);
      Time : Time;
   end record;

   -- Array of events
   type Event_Array is array (1..10) of Event;
   Events : Event_Array;
   Event_Count : Integer := 0;

   -- Add an event
   procedure Add_Event (Name : String; T : Time) is
   begin
      Event_Count := Event_Count + 1;
      Events(Event_Count) := Event'(Name => Name, Time => T);
   end Add_Event;

   -- Check and execute events
   procedure Check_Events is
      Now : Time := Clock;
   begin
      for I in 1..Event_Count loop
         if Now >= Events(I).Time then
            Put_Line("Event: " & Events(I).Name & " at " & To_String(Events(I).Time));
         end if;
      end loop;
   end Check_Events;

begin
   -- Add some events
   Add_Event("Meeting", Clock + Minutes(30));
   Add_Event("Lunch", Clock + Hours(2));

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
   Difference : Day_Duration;
   Total_Seconds : Second_Duration;
begin
   -- Get start and end times from user
   Put("Enter start time (YYYY-MM-DD HH:MI:SS): ");
   Get_Line(To_String(Start_Time));
   Start_Time := Value(To_String(Start_Time));

   Put("Enter end time (YYYY-MM-DD HH:MI:SS): ");
   Get_Line(To_String(End_Time));
   End_Time := Value(To_String(End_Time));

   -- Calculate difference
   Difference := End_Time - Start_Time;
   Total_Seconds := To_Seconds(Difference);

   -- Print result
   Put_Line("Time difference: " & To_Duration_String(Difference));
   Put_Line(
      "Total: " &
      Integer'Image(Integer(Total_Seconds / 3600)) & " hours, " &
      Integer'Image(Integer((Total_Seconds mod 3600) / 60)) & " minutes, " &
      Integer'Image(Integer(Total_Seconds mod 60)) & " seconds"
   );
end Time_Difference_Calculator;
```

---

## **19. Example: Recurring Event**

```ada
with Ada.Calendar; use Ada.Calendar;
with Ada.Text_IO; use Ada.Text_IO;

procedure Recurring_Event is
   -- Every 3 days
   Interval : Day_Duration := 3.0;
   Next_Event : Time := Clock + Interval;
begin
   loop
      Put_Line("Event triggered at " & To_String(Clock));
      delay until Next_Event;
      Next_Event := Next_Event + Interval;
   end loop;
end Recurring_Event;
```

---

## **20. Performance Considerations**

- **`Clock` is efficient**: Calling `Clock` is typically a **constant-time operation** (O(1)).
- **Time arithmetic is fast**: Adding/subtracting durations is **O(1)**.
- **Formatting/parsing is slower**: Use `To_String` and `Value` sparingly in performance-critical code.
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

A: Use `Ada.Calendar.Time_Zones.UTC_Time(Clock)`.

### **Q: How do I convert a `Time` to a Unix timestamp?**

A: Unix timestamps count seconds since **1970-01-01 00:00:00 UTC**. Use:

```ada
Unix_Epoch : constant Time := Time_Of(1970, 1, 1, 0, 0, 0, 0.0);
Unix_Timestamp : Second_Duration := To_Seconds(Now - Unix_Epoch);
```

### **Q: How do I check if a year is a leap year?**

A: Use `Is_Leap_Year(Year)`.

### **Q: How do I get the day of the week for a date?**

A: Use `Day_Of_Week(Time)`. Returns `1` (Monday) to `7` (Sunday).

### **Q: How do I add a month to a date?**

A: Split the time, increment the month, handle overflow, and recombine with `Time_Of`.

### **Q: How do I format a `Time` as "DD/MM/YYYY"?**

A: Use `Ada.Calendar.Formatting`:

```ada
Set_Output_Format("DD/MM/YYYY");
Put_Line(To_String(Now));
```

### **Q: How do I parse a date string like "2026-08-02"?**

A: Use `Value` from `Ada.Calendar.Formatting`:

```ada
Parsed_Time := Value("2026-08-02");
```

### **Q: How do I handle time zones in Ada?**

A: Use `Ada.Calendar.Time_Zones` (Ada 2012+). Example:

```ada
Local_Time := Clock;
UTC_Time := Time_Zones.UTC_Time(Local_Time);
```

### **Q: How do I measure elapsed time?**

A: Subtract two `Time` values:

```ada
Start : Time := Clock;
-- ...
End_Time : Time := Clock;
Elapsed : Day_Duration := End_Time - Start;
```

### **Q: How do I pause execution for 1 second?**

A: Use `delay 1.0;` (requires `Ada.Real_Time` for sub-second precision).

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
| **`Day_Duration`**    | Duration in days (can be fractional).                    |
| **`Second_Duration`** | Duration in seconds (can be fractional).                 |
| **`Formatting`**      | Format and parse `Time` as strings.                      |
| **`Time_Zones`**      | Convert between UTC and local time (Ada 2012+).          |
| **`delay`**           | Pause execution for a duration.                          |
| **`delay until`**     | Pause execution until a specific time.                   |
| **`Is_Leap_Year`**    | Check if a year is a leap year.                          |
| **`Day_Of_Week`**     | Get the day of the week (1=Monday, 7=Sunday).            |


---

> **💬 Discussion**:  
> How do you currently handle time and dates in your Ada projects? Are there specific challenges (e.g., time zones, scheduling) you’d like to address with `Ada.Calendar`?