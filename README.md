# EmbryoPass

A web system that organizes and automates the appointments and visits of the **"Dra. Dora Virginia Chávez Corral" Embryology Museum**, Faculty of Medicine and Biomedical Sciences, Universidad Autónoma de Chihuahua (UACH), end to end.

🏆 **2nd place, Software Development** – 12th Project Fair, FMyCB UACH (May 2025), for its impact on how the museum organizes appointments and visits.

<!-- Add a screenshot: upload it to a docs/ folder and remove the comment marks below -->
<!-- ![EmbryoPass home page](docs/home.png) -->

## The problem

Every visit to the museum used to be coordinated by hand, for individual visitors and school groups alike:

- **Scattered messages:** requests arrived through different channels and had to be pieced together.
- **Capacity checked by hand:** each time slot was tracked separately, with a risk of double bookings.
- **One-by-one notices:** confirming, canceling or rescheduling meant writing to each visitor.

EmbryoPass brings the whole process into one place.

## Features

### For visitors
- Book an **individual visit** by choosing an available date and time.
- Request a **group visit** (for high schools and universities) with proposed dates and number of students.
- Get **automatic confirmation emails**, and cancel if needed.
- For group visits, receive an **Excel file** to register each student.

### For the museum (admin panel)
- See and control every **time slot and its capacity**, and expand each slot to see who is coming.
- **Accept or decline group visits**, confirm and reschedule dates, and add new time slots.
- **Upload student lists** from the Excel file the organizer sends back, with no manual data entry.
- **Filterable history** by period, name or institution, downloadable to Excel (individual visits, group visits, or both).

### Built in
- **No errors or double bookings:** no one can book the same slot twice or go over capacity. A full slot stops showing up.
- **Validated forms:** email confirmation to avoid typos, and checks for duplicate bookings.
- **Automatic notifications:** every booking, cancellation or change emails both the visitor and the museum.
- **Secure access:** only museum staff can enter the admin panel, with a username and a secure password.
- Works on **phone and computer**.

## How it works

1. **Choose a visit type:** individual visit or institutional group visit.
2. **Fill in a form:** the system checks for errors and duplicate bookings.
3. **Email confirmation:** the visitor and the museum are notified automatically.
4. **Excel round trip:** the group gets an Excel file with its details already filled in, lists its students, and the museum uploads it.
5. **Managed from the panel:** accept, assign dates, cancel and add new time slots.
6. **Everything is recorded:** a filterable history that downloads to Excel, ready for the museum's reports and statistics.

## Tech stack

| Part of the system | What was used |
|---|---|
| Backend | Python with Flask |
| Database | PostgreSQL |
| Frontend | HTML and Bootstrap |
| Email delivery | Automated through Gmail |
| Hosting | Render.com |

The site's interface is in Spanish.

<!-- If the site is public, add the link here: **Live site:** https://... -->

## Status

The system is being prepared for implementation at the museum.

## Author

Developed by **Marcela Valles Flores**, Biomedical Engineering, UACH.

Thanks to Dra. Dora Virginia Chávez Corral and the Embryology Museum for their support.
