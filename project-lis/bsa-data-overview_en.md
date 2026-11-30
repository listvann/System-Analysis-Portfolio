# LIS Integration & Data Analytics: BSA & Data View

A concise look at our LIS-to-EHR workflow (`POST /api/v1/webhook/lab-results`, RabbitMQ, Transactional Outbox) and data layer (`Orders`, `Order_Items`, `Samples`, `Results`, `Reagent_Lots`, `Container_Routing`) from a Business Systems Analyst and data perspective.

## Business & Operational Problems Addressed

* **No duplicate clinical records during retries:** `message_id` and `X-Idempotency-Key` stay constant across retries, while `X-Request-ID` changes per HTTP call—so network hiccups do not create double entries in the EHR.
* **Lab validation stays fast when the EHR is slow or down:** validating a result writes to the LIS DB and `outbox_messages` first, then a background worker pushes to RabbitMQ and sends the webhook. Lab staff are not blocked by downstream timeouts or `5xx` responses.
* **Clean separation of identifiers, PHI, and reagent batches:** order number (`iln`), order root (`inz`), sample barcode (`inz` + `container_code`), and internal `lot_id` each serve a distinct role. Internal reagent lot tracking (`Reagent_Lots`) stays inside the LIS while validated clinical results go out to the EHR.

## Metrics & Data Quality Checks We Track

* **Turnaround Time (TAT) & SLA:** time from specimen collection (`Orders.collection_datetime`) to validation (`Results.validated_at`), using both median (`p50`) and average so rare delays do not skew the picture.
* **Data hygiene & completeness:** orders sitting past the collection window with no registered tubes, `COMPLETED` orders missing `VALIDATED` items from `Order_Items`, and sample rejection rates (`Samples.status = 'REJECTED'`).
* **Reagent lot health:** remaining tests (`Reagent_Lots.remaining_tests`) and `REJECTED` result share per lot to spot low stock or batch issues early.
* **Webhook delivery health:** retry volume, `DLQ` traffic (`lis.results.dlq`), and error responses (`400`, `401`, `404`, `409`, `500`).

## Related Project Files

* **Data & SQL:** [database_en.md](database_en.md), [analytics-dq-kpi_en.md](sql/analytics-dq-kpi_en.md)
* **API & messaging:** [api-results_en.md](api-results_en.md), [api-results-swagger_en.yaml](api-results-swagger_en.yaml), [message-broker_en.md](message-broker_en.md)
* **Postman checks:** [api-testing_en.md](postman/api-testing_en.md), [lis-webhook-collection.json](postman/lis-webhook-collection.json)
