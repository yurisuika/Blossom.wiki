### Config Options

These are Blossom's config options and what they control.

#### Exposed

If leaves must be exposed to a non-solid block for bees to attempt to grow. Set to either _true_ or _false_.

#### Rate

tick rate of bee attempts to grow leaves to flowering leaves. Must be at least _1_.

#### Count

A min-max count range of apples dropped upon shearing. Min must be between _0_ and _64_. Max must be between _1_ and _64_.

***

### Default Config

Here is an example of the default config.

```json
{
  "exposed": true,
  "rate": 5,
  "count": {
    "min": 2,
    "max": 4
  }
}
```