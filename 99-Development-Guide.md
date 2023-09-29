# Adding new rules
TO DO

# Creating additional workflow
TO DO

# Pre-commits
For continuous integration, enable `pre-commit` by:
```bash
pre-commit
```

# Unit test
To run unit test:
```bash
pytest --cov=.tests/unit .tests/unit/
```

PS: might need to do `pip install pytest-cov`

# Updating the documentation
## Automatically generate table of pipelines
```python
# pip install tabulate # required for markdown conversion
import pandas as pd
import yaml

with open("../workflow/rules.yaml", "r") as file:
    pipelines = yaml.safe_load(file)

references = []
table = {}
for key, value in pipelines.items():
    keyword = key
    description = value["description"]
    links = []
    for link in value["link"]:
        link = f"[{link.split('/')[-1]}]({link})"
    links.append(link)
    table[keyword] = {"Keyword" : keyword,
                     "Description" : description,
                     "Links" : ", ".join(links)}
    for reference in value["references"]:
        references.append(reference)
df = pd.DataFrame.from_dict(table).T.reset_index(drop=True)

for i in references:
    print(f"> - *{i}*")
    
df.to_markdown()
```