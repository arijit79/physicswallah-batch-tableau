# Tableau build notes

Dashboard font: Calibri style soft sans.
Connect Tableau to data/physicswallah_batch_tableau_cleaned.csv.
Calculated field Flag Rate: AVG([test_improved]) formatted as percentage.
Calculated field Total Value: SUM([batch_fee_inr]).
Worksheets: bar chart by course_batch, monthly line chart, flag rate bar chart, scatter of attendance_percent against batch_fee_inr.
Filters: course_batch, study_mode, date month.
Honest note: dashboard.png is a preview rendered to this spec. No packaged Tableau workbook is included.
