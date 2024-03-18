# Delete

To remove measurements, for example, sun rise events that were created due to restart of home assistant

    influx delete --bucket homeassistant --start '2024-03-17T08:00:00Z' --stop '2024-03-17T18:00:00Z' --predicate '_measurement="sensor.aurinko_state"'