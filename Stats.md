## Global stats


From beginning to 2025-03-05
- 1400 changesets
- more than 250 notes

2021 to 2024-01-04
- 593 changesets (30 deletion changesets) - [link](https://osmcha.org/?filters=%7B%22comment%22%3A%5B%7B%22label%22%3A%22%23osmapp%22%2C%22value%22%3A%22%23osmapp%22%7D%5D%2C%22date__gte%22%3A%5B%7B%22label%22%3A%222021-04-24%22%2C%22value%22%3A%222021-04-24%22%7D%5D%2C%22date__lte%22%3A%5B%7B%22label%22%3A%222024-01-05%22%2C%22value%22%3A%222024-01-05%22%7D%5D%7D)
- 68 notes - [link](https://ent8r.github.io/NotesReview/?view=list&query=osmapp&limit=250)





## Monthly stats

| month | [vercel functions][1] | [maptiler tiles][2] | [changesets][3] | [notes][4] | umami SSR
| ----- | --------------------- | ------------------- | --------------- | ---------- | ---------
| 24/5  | [53k][2405]           | 553,318             | 53 (11)         | 7
| 24/6  | [46k + 6k][2406]      | 592,193             | 66 (19)         | 5
| 24/7  | [64k + 8k][2407]      | 402,752             | 180 (108)       | 4
| 24/8  | [69k + 11k][2408]     | 373,719             | 63 (17)         | 7
| 24/9  | 92k + 32k             | 691,117             | 208 (97)        | 21
| 24/12 | [628k][2412] *        | 609,211             | 172 (78)        | 10         | avg 100 visitors/day 
| 25/2  | 949k *                | 1,200,000           | 200 (56)        | 11         | avg 300 visitors/day
| 25/6  | 466k *                | 1,276,339           | 223 (81)        | 8

(*) ai bots are [DDoSing](https://github.com/zbycz/osmapp/issues/986)..

- **vercel function** is total function invocations for osmapp+openclimbing  (last 30 days to allow better comparison)
- **changesets** non-climbing changesets are in brackets

-----



[1]: https://vercel.com/osm-app-team/~/usage/networking-top-paths?projectId=Qmb4HvSwhfLRJYf8UF6ZRN7FPCKxoeFgiSpVRUwaSdA92V&from=1725141600000&to=1727733599000
[2]: https://cloud.maptiler.com/account/analytics?chart=bar&classifier=services&period=last_billing_period&group=request
[3]: https://osmcha.org/?filters=%7B%22comment%22%3A%5B%7B%22label%22%3A%22%23osmapp%22%2C%22value%22%3A%22%23osmapp%22%7D%5D%2C%22date__gte%22%3A%5B%7B%22label%22%3A%222025-06-01%22%2C%22value%22%3A%222025-06-01%22%7D%5D%2C%22date__lte%22%3A%5B%7B%22label%22%3A%222025-07-01%22%2C%22value%22%3A%222025-07-01%22%7D%5D%7D
[4]: https://ent8r.github.io/NotesReview/?view=list&query=osmapp&limit=250&status=all&after=2025-06-01&before=2025-07-01

[2405]: https://github.com/zbycz/osmapp/assets/385047/2801beca-7026-49ee-8713-9e20a196681c
[2406]: https://github.com/zbycz/osmapp/assets/385047/5d64b446-9643-46c1-ba13-1809cc12d7a7
[2407]: https://github.com/user-attachments/assets/eb775fde-3ac1-475d-a511-35e761dc57d6
[2408]: https://github.com/user-attachments/assets/bac80d2b-2c70-41b2-84e9-93e6e9c06618
[2412]: https://github.com/user-attachments/assets/74ade041-b1eb-45ce-a68d-bd248fc2a785



# Maptiler tiles consumption (sponsorship)

![image](https://github.com/user-attachments/assets/cb682bc6-0be6-4c87-b2e3-793c0fa556b6)


-----

## Hackernews numbers (2023-12-28)

https://news.ycombinator.com/item?id=38795559

- optimization + more numbers here: https://github.com/zbycz/osmapp/pull/219

invocations of `osmapp.org/`:
- before hn: 100-300x/day
- during hn first 2 days: 50k/day 
   - on hobby plan: 64k
   - on pro trial plan: 38k

### Notes:


Strange 40k invocations without bandwidth peak:
![image](https://github.com/zbycz/osmapp/assets/385047/2b07ac8b-5463-4392-a469-ebb7c538adde)

