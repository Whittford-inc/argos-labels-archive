# Argos Labels Archive

A frozen snapshot, dated 2026-12-15, of machine-labeled global news metadata. It powers the News and Data Lab pages of [Argos Sentinel](https://github.com/Whittford-inc/argos-sentinel), a free, open-source threat-intelligence workspace.

**It holds metadata only:** headlines, links and labels. There is no article text.

## Contents

| Path | What it holds |
|---|---|
| `labels_all/<CC>_<n>.json.gz` | Labeled articles by country, 2,000 per file, newest first |
| `labels_all/t_<topic>.json.gz` | Samples for each topic |
| `labels_all/index.json.gz` | Index of the files |
| `labels_all/agg.json.gz` | Aggregate index |

Each article is one row:

`[date, headline, URL without scheme, domain, topic, tone, subtype, confidence, entities]`

Topic files add the country code as a tenth field.

## Read a file

```sh
python3 -c "import gzip,json,sys; print(json.load(gzip.open(sys.argv[1],'rt')))" labels_all/t_cyber.json.gz
```

## Accuracy

Labels are machine-made and can be wrong. Accuracy on held-out articles was 0.771, so check the source before relying on a label.

## Source and related repositories

News metadata comes from the [GDELT Project](https://www.gdeltproject.org/), used under its terms with citation.

| Repository | Role |
|---|---|
| [argos-sentinel](https://github.com/Whittford-inc/argos-sentinel) | The application and live site |
| [ARGOS-Data](https://github.com/Whittford-inc/ARGOS-Data) | The full dataset, newer articles and threat indicators |
| [argos-sentinel-data](https://github.com/Whittford-inc/argos-sentinel-data) | Append-only daily archive |
