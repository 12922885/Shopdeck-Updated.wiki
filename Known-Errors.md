## 007-6016
This means the cia you were using is invalid or encrypted. Try redoing the cia guide on this wiki.

## 007-2001
This can happen for multiple reasons, first is prob a proxy setup issue, try redoing the proxy. Or If you are using the original shopdeck repo, there is an issue were US nnids (because america is america) the 3ds sends a sales tax request, but they for some reason never added the fix for it to the repo. So it sends this error, You can fix this by in api/views.py putting this line of code in it: `@csrf_exempt`
`def tax_location(request):`
   `try:`
      `ds = Client3DS.objects.get(consoleid=request.session["deviceid"])`
   `except:`
      `return JsonResponse({"error": {"code": "3010","message": "The connection to the server has\ntimed out due to user inactivity.\n\nPlease restart Nintendo eShop\nand try again."}}, status=400)`
   `res = {"tax_location": {"state": "United States", "state_code": ds.country, "id": 71647}}`
   `return JsonResponse(res)`

## 007-0614
This is a error mostly associated with the ticket of the app your trying to install is already installed on your system, try deleting it using fbi.

## 005-4800
This is associated with maybe the same title id being used on different titles.