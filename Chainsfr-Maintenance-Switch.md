# Turn on maintenance mode
1. Go to CloudFront Distributions
2. Select desired distribution
3. Click Behaviors tab
4. Edit the behavior corresponding to the origin "S3-maintenance.chainsfr.com"
5. Rewrite Path Pattern from "/disabled/*" to "*"
6. click "Yes, edit" button to activate
7. (optional) may need to invalidate CDN
8. Wait till CDN is refreshed and a maintenance should show up for the distribution

# Turn off maintenance mode
1. Follow all steps in "Turn on maintenance mode" section
2. Rewrite Path Pattern from "*" to "/disabled/*"