# argos-labels-archive

Frozen snapshot of machine-labeled global news metadata used by the Argos Sentinel Data Lab and News pages.

- `labels_all/<CC>_<n>.json.gz`: labeled articles per country, 2,000 per chunk, newest first. Row = [date, headline, URL without scheme, domain, topic, tone, subtype, confidence, entities].
- `labels_all/t_<topic>.json.gz`: per-topic samples. `labels_all/index.json.gz` and `agg.json.gz`: indexes.
- Only metadata (headline, link, labels). No article text.
- News metadata comes from the GDELT Project (https://www.gdeltproject.org/), used under its terms with citation. Labels are machine-made (held-out accuracy 0.771) and can be wrong.
- Newer articles are in https://github.com/Whittford-inc/ARGOS-Data (live/ folder).
