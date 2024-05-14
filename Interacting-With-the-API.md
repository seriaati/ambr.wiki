## How-To
To interact with the Project Ambr API, use the `AmbrAPI` class.

```py
import ambr

async with ambr.AmbrAPI() as api:
    await api.fetch_characters()
```

You can find all methods that the client has in `[ambr/client.py](https://github.com/seriaati/ambr/blob/main/ambr/client.py)`