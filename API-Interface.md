To obtain a token for the user, do the following:

    curl -u test@weblyzard:demo https://api.weblyzard.com/0.2/token

With that token, the following operations are possible

ADD:

    curl -H 'Authorization: Bearer <token>' -d @observation.json https://api.weblyzard.com/0.2/observations/weblyzard.com/test/<indicator-id>

RETRIEVE:

    curl -H 'Authorization: Bearer <token>' https://api.weblyzard.com/0.2/observations/weblyzard.com/test/<indicator-id>/<observation-id>

UPDATE:

    curl -H 'Authorization: Bearer <token>' -d @observation.json https://api.weblyzard.com/0.2/observations/weblyzard.com/test/<indicator-id>/<observation-id>

DELETE:

    curl -H 'Authorization: Bearer <token>' -XDELETE https://api.weblyzard.com/0.2/observations/weblyzard.com/test/<indicator-id>/<observation-id>