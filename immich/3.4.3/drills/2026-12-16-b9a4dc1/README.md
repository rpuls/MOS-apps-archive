# immich drill on b9a4dc1d9ba0

Pull request: [#388](https://github.com/rpuls/my-own-suite/pull/388)

On `b9a4dc1d9ba0`: `@update immich` passed, `@app-dr immich` failed at `suite-sign-in:immich`.

#### `@update immich` passed

✓ reset · ✓ owner · ✓ drive · ✓ install:immich · ✓ app:immich · ✓ platform-update:wait · ✓ update:immich · ✓ verify:immich · ✓ routes · ✓ compare · ✓ network

- `app:immich`: ✓ sign in as the administrator MOS created · ✓ upload photos · ✓ its background jobs make previews · ✓ put them in an album · ✓ copy a photo onto the drive and plug it back in
- `verify:immich`: ✓ sign in · ✓ the photos, their files and the album are still there · ✓ the photo on the drive is still there

##### Network: Problems

None.

##### Network: immich

Updated in `update:immich`: Before is everything until that step, After is from it on.

| Host | Channel | From | Steps | Before | After | In review |
| --- | --- | --- | --- | --- | --- | --- |
| `huggingface.co` | server | immich-machine-learning | app:immich | ✓ |  | yes |
| `cas-server.xethub.hf.co` | server | immich-machine-learning | app:immich | ✓ |  | yes |
| `us.aws.cdn.hf.co` | server | immich-machine-learning | app:immich | ✓ |  | yes |

New after the update: none.

#### `@app-dr immich` failed at `suite-sign-in:immich`

✓ reset · ✓ owner · ✓ drive · ✓ install:immich · ✓ app:immich · ✓ backup:bucket · ✓ reset · ✓ owner · ✓ restore:bucket · ✓ verify:immich · ✗ suite-sign-in:immich

- `app:immich`: ✓ sign in as the administrator MOS created · ✓ upload photos · ✓ its background jobs make previews · ✓ put them in an album · ✓ copy a photo onto the drive and plug it back in
- `verify:immich`: ✓ sign in · ✓ the photos, their files and the album are still there · ✓ the photo on the drive is still there
- `suite-sign-in:immich`: ✗ sign in with My Own Suite

```text
Error: the app should send the browser to My Own Suite to sign in
expect(page).toHaveURL(expected) failed
Expected: predicate to succeed
Received: "http://immich.mos.lab/auth/login"
Timeout:  60000ms
App page 1: http://immich.mos.lab/photos
  snapshot: test/e2e/results/20261216-194925-app-dr-immich/failures/11-immich-page-1.yaml
App page 2: http://immich.mos.lab/auth/login
  snapshot: test/e2e/results/20261216-194925-app-dr-immich/failures/11-immich-page-2.yaml
```

##### Network: Problems

None.

##### Network: immich

| Host | Channel | From | Steps | In review |
| --- | --- | --- | --- | --- |
| `huggingface.co` | server | immich-machine-learning | app:immich | yes |
| `cas-server.xethub.hf.co` | server | immich-machine-learning | app:immich | yes |
| `us.aws.cdn.hf.co` | server | immich-machine-learning | app:immich | yes |

### update: before and after

![update: before and after](update/compare.png)
