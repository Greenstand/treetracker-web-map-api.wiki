# Web Map Test Cases

## Test via http://test.treetracker.org

1. Full map load & browse
   1. Captures display at all zoom levels
   1. Capture details display correctly
   1. Zoom targets work reasonably well
   1. Out of bounds feature works reasonably well
   1. Page through individual trees slides (next tree button on tree image)
1. Sharing feature
1. Organizational map
   1. http://test.treetracker.org/?map_name=freetown
   1. TODO: more setup required by dev team
1. Wallet map
   1. http://test.treetracker.org?wallet=Scotty.Marks30
   1. http://wallet.test.treetracker.org/@Scotty.Marks30
       1. This link should show wallet info (token, etc)
1. Individual tree
   1. http://test.treetracker.org/?treeid=1055670
1. Embedded map
   1. http://www.thehaititreeproject.org/tree-tracker
1. Different browsers and devices
   1. Browsers: Chrome, Safari, Firefox, Brave
   1. Devices: mobile devices and laptops
   1. Operating Systems: Mac, Windows, Linux, Android, iOS
1. Special features
   1. Freetown tile layer (map imagery in Freetown, Sierra Leone)
   1. Trees with extra data
        1. http://test.treetracker.org/?treeid=1030696
        1. http://test.treetracker.org/?flavor=justdiggit
1. File issues to github, after done with all use cases post to #quality_control about the status (passed, mostly working, broken)


## Notes:
* Performance testing is not needed on the test environment (test.treetracker.org)
