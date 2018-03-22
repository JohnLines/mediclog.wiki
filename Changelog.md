# ChangeLog

Significant changes for each release, most recent at the top.

## V0.2.1 - 2018-03-22

When a + or - button is clicked next to a cleared field, the field is set to a default value before the increment or decrement happens. Closes [#8](https://github.com/JohnLines/mediclog/issues/8)

The filename used in the internal storage, which was hard-wired to mediclog.txt is now a preferences item, currently defaulting to mediclog.txt for compatibility. This is likely to migrate to mediclog.csv as a default in a future release as Gmail can then be used to send the file. Closes [#7](https://github.com/JohnLines/mediclog/issues/7)