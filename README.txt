AINBONDHU - Vercel deploy guide (Bangla/Banglish)

Folder-er bhitore: index.html, api/chat.js, manifest.json, sw.js, icon-*.png, vercel.json

OPTION A: GitHub diye (sobcheye sohoj)
1) github.com e new repo (Public/Private) banan, ei folder-er sob file upload korun (api folder soho).
2) vercel.com e login (GitHub diye) -> Add New -> Project -> oi repo Import korun.
3) Deploy er age "Environment Variables" e din:
   Name:  ANTHROPIC_API_KEY
   Value: apnar API key (console.anthropic.com theke neen)
4) Deploy chapun. Link pabein: https://xxxx.vercel.app

OPTION B: Vercel CLI
1) Node.js install korun. Terminal-e folder-e giye: npm i -g vercel
2) vercel          (login kore projek create korun)
3) vercel env add ANTHROPIC_API_KEY   (key paste korun, Production select korun)
4) vercel --prod

NOTE: API key kokhono index.html e likhben na, GitHub e public korben na.
Key change korle: Vercel -> Project -> Settings -> Environment Variables -> Redeploy.
Chatbot kaj na korle app nijei offline keyword-assistant e fire jay.
