# Python Day 62 Notes: Date and Time Handling

`date` is a day, `datetime` is a day with time, `timedelta` is a duration. A datetime with a time zone is called **aware**. Store UTC and convert for display.
```python
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

now = datetime(2026, 12, 30, 12, 0, tzinfo=timezone.utc)
ist = now.astimezone(ZoneInfo("Asia/Kolkata"))
print(ist.strftime("%d-%m-%Y %H:%M"))      # 30-12-2026 17:30
d = datetime.strptime("25-12-2026", "%d-%m-%Y")
print((d + timedelta(days=7)).date())      # 2027-01-01
```
`strptime` reads text; `strftime` writes text. On Windows, run `pip install tzdata` if the zone is not found.
**Practice:** count the days to your birthday.
