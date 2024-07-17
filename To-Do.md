- Add feature to dis-/enable storing of all exact values from each measurement


- Rewrite the whole project in C/C++ to make it more efficient


- Add OUT-Value calculation to Raspberry Pi Output:
`SELECT
  FROM_UNIXTIME(UNIX_TIMESTAMP(time_utc) DIV 30 * 30) AS time_interval,
  AVG(SQRT(
    POW(x_value - out_value, 2) +
    POW(y_value - out_value, 2) +
    POW(z_value - out_value, 2)
  )) AS avg_magnetic_field_strength
FROM
  `mgfield.buetzfleth2`.rawmeasurements
GROUP BY
  time_interval
ORDER BY
  time_interval;`