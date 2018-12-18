```
import json
def parse_to_str(parsed_json):
    return json.dumps(parsed_json, ensure_ascii=False)

def parse_to_json_obj(url):
    return json.loads(get_json(url))
```