
const CACHE='jarvis-mobile-v3-pages';
const ASSETS=['./','./index.html','./manifest.webmanifest','./icon.svg'];

self.addEventListener('install',e=>
  e.waitUntil(
    caches.open(CACHE).then(c=>c.addAll(ASSETS))
  )
);

self.addEventListener('activate',e=>
  e.waitUntil(
    caches.keys().then(keys=>
      Promise.all(
        keys.filter(k=>k!==CACHE).map(k=>caches.delete(k))
      )
    )
  )
);

self.addEventListener('fetch',e=>{
  const u=new URL(e.request.url);
  if(u.origin!==location.origin || u.pathname.includes('/api/')) return;
  e.respondWith(
    caches.match(e.request).then(r=>r||fetch(e.request))
  );
});
