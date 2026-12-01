<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Add events to your calendar</title>
  <style>
    body { font-family: sans-serif; max-width: 420px; margin: 40px auto; padding: 0 16px; text-align: center; }
    a { display: block; margin: 12px 0; padding: 14px; border-radius: 8px; background: #1a73e8; color: #fff; text-decoration: none; }
  </style>
</head>
<body>
  <h2>Add all 5 events to your calendar</h2>
  <p id="msg">Opening your calendar…</p>

  <a id="apple">Apple Calendar (iPhone / Mac)</a>
  <a id="google">Google Calendar</a>
  <a id="outlook">Outlook</a>
  <a id="download" download>Download .ics file</a>

  <script>
    const path = "blessingwisdom.github.io/christmas_at_city_church/ccc.ics"; 
    const https = "https://" + path;
    const webcal = "webcal://" + path;

    const links = {
      apple: webcal,
      google: "https://calendar.google.com/calendar/r?cid=" + encodeURIComponent(webcal),
      outlook: "https://outlook.live.com/calendar/0/addfromweb?url=" + encodeURIComponent(https) + "&name=My%20Events",
      download: https
    };
    for (const id in links) document.getElementById(id).href = links[id];

    const ua = navigator.userAgent;
    const isIOS = /iPhone|iPad|iPod/.test(ua) || (ua.includes("Mac") && "ontouchend" in document);
    const isMac = /Macintosh/.test(ua) && !isIOS;
    const isAndroid = /Android/.test(ua);

    if (isIOS || isMac) {
      window.location.href = links.apple;
    } else if (isAndroid) {
      window.location.href = links.google;
    } else {
      document.getElementById("msg").textContent = "Choose your calendar:";
    }
  </script>
</body>
</html>
