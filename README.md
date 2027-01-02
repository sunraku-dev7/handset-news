# Handset news

Handset Store checks these files for new announcements, blog posts, app requests and newly added apps.

- `news.json` has the newest of each, and the ids of apps hidden from the store.
- `approved.json` lists the apps accepted from requests.
- `community.json` has the blog posts and open requests with their counts.
- `reviews.json` has the stars, newest reviews and votes of each app.

The store's server writes and signs them all. The app ignores any file with a wrong signature, so editing one by hand changes nothing on phones.

The app is at https://github.com/sunraku-dev7/handset-store
