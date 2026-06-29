# Use the pre-built router portals
You can download all pre-built portals available for fluxion from the [sites' repository](https://github.com/FluxionNetwork/sites). Download the sites and extract them into
```
fluxion/attacks/Captive Portal/sites/
```

## Adding fluxion support
If you're up to the [simple] task, you can make the portal pages work with fluxion yourself by following the "[making portals work with Fluxion](https://github.com/FluxionNetwork/fluxion/wiki/Preparing-portals-for-fluxion)" guide. Alternatively, you can share your web page and we'll **eventually** get around to making it functional ourselves, probably...

## Adding it to fluxion
After adding support for fluxion to your router's portal UI, you must store it in its own independent directory containing all its pages and assets. A portal directory must follow the naming scheme "BrandOrMaker_Language.portal" to be properly detected by fluxion. Once completely prepared, the portal can be moved to "fluxion/attacks/Captive Portal/sites/" for fluxion to use.