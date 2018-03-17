http://www.georgestarcher.com/splunk-metrics-getting-data-in-my-hec-class/

`testevent = http_event_collector(http_event_collector_key, http_event_collector_host)`

`# Start event payload and add the metadata information`
`payload = {}`
`payload.update({"source":"witness"})`
`payload.update({"host":"laptop"})`
`payload.update({"event":"metric"})`

`# Report 50,000 Crimes`
`# Do NOT make more than 99,999 events in same timestamp.`
`# It will cause Splunk to error on any searches due to more 100K or more events in the index for the same timestamp.`

`for i in range(50000):`
    `metrics = {}`
    `metrics.update({"metric_name":"victims"})`
    `metrics.update({"_value":i%25})`
    `payload.update({"fields":metrics})`
    `testevent.batchEvent(payload)`
`testevent.flushBatch()`