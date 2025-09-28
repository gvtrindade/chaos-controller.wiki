This page details the sync logic for pairing controllers and receivers

## Controller

<details>
<summary>Brand new controller</summary>

  - Turn on
  - Tries to sync to any receivers
  - If it finds, connect to it
  - Saves unique id
  - Accepts input
  - If it does not find, turn off after one minute
</details>

<details>
<summary>Controller already connected to a receiver</summary>

- Turn on
- Tries to sync to connected receiver
- If it finds, connect to it
- Accepts input
- If it does not find, turn off after one minute
</details>
