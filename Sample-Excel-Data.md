## Sample Excel Dataset Starting with Initial Data Worksheet Saved as CSV for a Single Participant 'LILLY' used in the Hippotherapy Measure HEAT.

```
HEATstat HEATdyn HEATSP	HEATsoc HEATTOT	tot/Stat FData	Session	FData	Session
_______________________________________________________________________________
17	33	10	8	68	4	4	1	4.8462	4
15	30	9	7	61	4.0667	4.0667	2	4.6429	3
14	30	11	10	65	4.6429	4.6429	3	4.625	14
13	30	10	10	63	4.8462	4.8462	4	4.4375	11
17	31	10	10	68	4	4	5	4.3792	13
16	32	12	10	70	4.375	4.375	6	4.375	6
16	32	8	7	63	3.9375	3.9375	7	4.1765	10
14	26	9	9	58	4.1429	4.1429	8	4.1429	8
16	25	11	10	62	3.875	3.875	9	4.1333	12
17	33	12	9	71	4.1765	4.1765	10	4.0667	2
16	35	7	13	71	4.4375	4.4375	11	4	1
15	29	9	9	62	4.1333	4.1333	12	4	5
				ABSENT	4.3792	4.3792	13	3.9375	7
16	34	13	11	74	4.625	4.625	14	3.875	9

```
NOTE 1: FData and Session in the last 2 columns are ordered together either 'up' or 'down' depending upon the relationship of the first and last data value of the original data - in this case 'HEATstat'. The Session data are ordered together with the FData to keep the relationship of the session and the data. This is important when analyzing the 'change point,' where the participant adapts to the data. Finally, the last 2 columns, 'FData' and 'Session' are copied and pasted into a new workbook, saved in Documents folder for analysis in SPRE.

NOTE 2: In statistics, the kth order statistic of a statistical sample is equal to its kth-smallest value. Together with rank statistics, order statistics are among the most fundamental tools in non-parametric statistics. The relationship of the first and last values of the order statistics in a column are used above to order the 'y' value dataset 'FData'. 