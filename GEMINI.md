# Meta Ads by AdPlug

These tools read and change the person's Meta ad accounts (Facebook and Instagram) through AdPlug.

## Start here

Call `adplug_get_status` once per conversation. If Meta Ads isn't connected, show the person the steps it returns and stop there. Call it again only after they say they've connected it.

Then call `meta_ads_list_accounts`. It returns the ad accounts, Facebook Pages and linked Instagram accounts. If more than one fits and the person didn't say which, ask.

## Which tool to use

- Results by campaign, ad set, ad, placement or age and gender: `meta_ads_performance`.
- Ads that aren't delivering: `meta_ads_diagnose`.
- Campaigns, ad sets, ads and audiences: `meta_ads_list` and `meta_ads_get`.
- Targeting options and audience size: `meta_ads_targeting_search`.
- Competitors' ads: `meta_ad_library_search`. It returns links to Meta's Ad Library, not the ads themselves.

## Before any change

1. Preview it with `meta_ads_preview_mutation`.
2. Show the person the preview and wait for a clear yes.
3. Run `meta_ads_execute_mutation` with the same `operation` and `params` as the preview.

New campaigns, ad sets and ads start paused. Tell the person, and only switch one on when they ask. Posts, replies and conversion events go live as soon as the execute tool runs. A test (`create_creative_test` or `create_ab_test`) also starts then, on ads that may already be live, unless you set a later `start_time`.
