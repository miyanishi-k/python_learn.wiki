## Dataflowの実行コマンド

### 海外aspのclick_logとblock_logsをまとめて、asp_m_idごとに秒間クリック数を計算してStorageに書き出す

```shell
PROJECT=cyberagent-013
BUCKET=gs://car-temp


python -m load_click_block_log \
  --project $PROJECT \
  --job_name $PROJECT-extract-clicklog-job \
  --runner DataflowRunner \
  --staging_location $BUCKET/staging \
  --temp_location $BUCKET/temp \
  --date "2017-07-26"\
  --asp_id 361 \
  --dataset "foreign_asp" \
  --output $BUCKET/foreign_log/click_block_merged
```

ソースコード
`CountElements` のところは、`len(document[1])`もしくは`len(list(document[1]))`で数えられるはずだが、
GCPのDataflowのバージョンが古いせいか動かないので、こうして行数数える。
結果はtsv形式でStorageに書き出す。

```Python
"""
click_logとblock_logsから期間、asp_id指定でログ取得する
"""

from __future__ import absolute_import

import argparse
from datetime import datetime as dt
import logging
import apache_beam as beam

class CountElements(beam.DoFn):
    def process(self, element):
        logging.info(element)
        counter = 0
        for e in element[1]:
            counter+=1
        yield (str(element[0][0]), str(element[0][1]), str(element[0][2]), str(counter))

def run(argv=None):
    parser = argparse.ArgumentParser()
    parser.add_argument("--date",
                        default=dt.now().strftime('%Y-%m-%d'),
                        help=("Input date"))
    parser.add_argument('--asp_id')
    parser.add_argument('--dataset',default="foreign_asp")
    parser.add_argument('--output')
    known_args, pipeline_args = parser.parse_known_args(argv)

    with beam.Pipeline(argv=pipeline_args) as p:
        # 秒間クリック数カウントで取得して、後々ローカルで幅を10分とか1時間に変更する

        click_query = "select asp_id,asp_m_id,click_date from {}.click_log WHERE _PARTITIONTIME = TIMESTAMP('{}') and asp_id = {}".format(known_args.dataset, known_args.date, known_args.asp_id)
        block_query = "select asp_id,asp_m_id,blocked_at as click_date from {}.block_logs WHERE _PARTITIONTIME = TIMESTAMP('{}') and asp_id = {}".format(known_args.dataset, known_args.date, known_args.asp_id)

        logging.info("query: {}".format(block_query))

        click_rows = p | "load click_log from bq" >> beam.io.Read(beam.io.BigQuerySource(query=click_query))
        block_rows = p | "load block_log from bq" >> beam.io.Read(beam.io.BigQuerySource(query=block_query))

        proc = (click_rows, block_rows) \
        | "concat click_log and block_log" >> beam.Flatten() \
        | "set key" >> beam.Map(lambda v: ([v["asp_id"], v["asp_m_id"],v["click_date"]], v)) \
        | "group by key" >> beam.GroupByKey() \
        | "count elemetns in each group" >> beam.ParDo(CountElements()) \
        | "post process" >> beam.Map(lambda x: "\t".join(x))

        proc | "write results" >> beam.io.WriteToText(known_args.output+"/"+known_args.date)

if __name__ == '__main__':
    logging.getLogger().setLevel(logging.INFO)
    run()
```

