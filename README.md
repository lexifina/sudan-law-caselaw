# Sudan law: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Sudan's case law, which global-law reads at `sudan/national/caselaw/`. Sudan's legislation is in [lexifina/sudan-law](https://github.com/lexifina/sudan-law).

Judgments reported in the Sudan Law Journal and Reports (مجلة الأحكام القضائية), the law report the Sudan Judiciary publishes, from the Judiciary's own online edition of the journal (sj.gov.sd, volumes from 1900 to 2019), and precedents from the Judiciary's older site (sudanjudiciary.org). One file per judgment and one commit per judgment, in judgment-date order, dated the day of judgment as the report states it (or 1 January of the report's volume year when the report gives no date; the file then says so in `date_basis`). Arabic, and English for the older reports. Layout: `<court>/<year>/<case>.md`, each with YAML front matter (court, date, number, url, source).

Both Judiciary sites are offline (sj.gov.sd answers "origin down"; sudanjudiciary.org has lapsed), so the texts are read from the Internet Archive's copies of their pages; each file names the archived copy it was read from. Judgments whose pages the Archive never kept are missing.

Protected matters are left out: personal-status and family cases (Sharia chamber appeals, custody, maintenance, divorce, marriage, succession), children, sexual offences, mental health and asylum.

Currently: 1,879 judgments from 1900-01-01 to 2019-01-01, 62.7% of the 2,996 judgments the Judiciary's online journal lists; 1,048 held back as protected or without text. By court: المحكمة العليا 828, محكمة الاستئناف 577, محاكم أخرى (مجلة الأحكام القضائية) 323, المحكمة العليا (High Court) 148, المحكمة الدستورية 3.
