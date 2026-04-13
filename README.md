export default function VoltzenLandingPage() {
  const services = [
    "Instalaciones eléctricas",
    "Mantenimiento eléctrico",
    "Tableros eléctricos",
    "Canalización y cableado",
    "Diagnóstico y reparación",
  ];

  const whatsappNumber = "56955379877";
  const whatsappLink = `https://wa.me/${whatsappNumber}`;
  const instagramLink = "https://instagram.com/voltzen.cl";

  return (
    <div className="min-h-screen bg-slate-950 text-white">
      <header className="sticky top-0 z-30 border-b border-white/10 bg-slate-950/90 backdrop-blur">
        <div className="mx-auto flex max-w-7xl items-center justify-between px-6 py-4">
          <div>
            <div className="text-2xl font-black tracking-tight text-white">Voltzen</div>
            <div className="text-xs font-semibold uppercase tracking-[0.25em] text-yellow-400">
              Servicios Eléctricos
            </div>
          </div>

          <nav className="hidden gap-6 text-sm text-slate-200 md:flex">
            <a href="#inicio" className="transition hover:text-yellow-400">Inicio</a>
            <a href="#servicios" className="transition hover:text-yellow-400">Servicios</a>
            <a href="#nosotros" className="transition hover:text-yellow-400">Nosotros</a>
            <a href="#contacto" className="transition hover:text-yellow-400">Contacto</a>
          </nav>
        </div>
      </header>

      <main>
        <section
          id="inicio"
          className="relative overflow-hidden border-b border-white/10 bg-gradient-to-br from-slate-950 via-slate-900 to-blue-950"
        >
          <div className="absolute inset-0 opacity-20">
            <div className="absolute left-0 top-0 h-72 w-72 rounded-full bg-blue-500 blur-3xl" />
            <div className="absolute bottom-0 right-0 h-72 w-72 rounded-full bg-yellow-500 blur-3xl" />
          </div>

          <div className="relative mx-auto grid max-w-7xl gap-10 px-6 py-16 md:grid-cols-2 md:items-center md:py-24">
            <div>
              <span className="inline-flex rounded-full border border-yellow-400/40 bg-yellow-400/10 px-4 py-1 text-xs font-semibold uppercase tracking-[0.25em] text-yellow-300">
                atención profesional y confiable
              </span>

              <h1 className="mt-6 text-4xl font-black leading-tight text-white md:text-6xl">
                Servicio eléctrico
                <span className="block text-yellow-400">profesional para cada necesidad</span>
              </h1>

              <p className="mt-5 max-w-xl text-base leading-7 text-slate-300 md:text-lg">
                En Voltzen Servicios Eléctricos ofrecemos trabajos con enfoque profesional,
                ordenado y confiable, tanto para necesidades domiciliarias como técnicas.
              </p>

              <div className="mt-8 flex flex-col gap-3 sm:flex-row">
                <a
                  href={whatsappLink}
                  target="_blank"
                  rel="noreferrer"
                  className="rounded-2xl bg-yellow-400 px-6 py-3 text-center font-bold text-slate-950 shadow-lg shadow-yellow-500/20 transition hover:scale-[1.02]"
                >
                  Cotizar por WhatsApp
                </a>
                <a
                  href="#servicios"
                  className="rounded-2xl border border-white/15 bg-white/5 px-6 py-3 text-center font-semibold text-white transition hover:bg-white/10"
                >
                  Ver servicios
                </a>
              </div>
            </div>

            <div>
              <div className="rounded-[2rem] border border-white/10 bg-white/5 p-3 shadow-2xl shadow-black/30 backdrop-blur">
                <img
                  src="/mnt/data/image(13).png"
                  alt="Ilustración de Voltzen"
                  className="h-full w-full rounded-[1.5rem] object-cover"
                />
              </div>
            </div>
          </div>
        </section>

        <section id="servicios" className="mx-auto max-w-7xl px-6 py-16 md:py-20">
          <div className="max-w-2xl">
            <p className="text-sm font-bold uppercase tracking-[0.25em] text-yellow-400">servicios</p>
            <h2 className="mt-3 text-3xl font-black md:text-4xl">¿Qué hacemos?</h2>
            <p className="mt-4 text-slate-300">
              Trabajamos con compromiso, orden y enfoque en la seguridad para entregar un servicio
              eléctrico confiable.
            </p>
          </div>

          <div className="mt-10 grid gap-5 md:grid-cols-2 xl:grid-cols-3">
            {services.map((service) => (
              <div
                key={service}
                className="rounded-[1.5rem] border border-white/10 bg-slate-900 p-6 shadow-lg shadow-black/20 transition hover:-translate-y-1 hover:border-yellow-400/40"
              >
                <div className="mb-4 inline-flex h-11 w-11 items-center justify-center rounded-2xl bg-yellow-400 font-black text-slate-950">
                  ⚡
                </div>
                <h3 className="text-xl font-bold text-white">{service}</h3>
                <p className="mt-3 text-sm leading-6 text-slate-300">
                  Servicio realizado con enfoque profesional, buena terminación y atención cercana.
                </p>
              </div>
            ))}
          </div>
        </section>

        <section id="nosotros" className="border-y border-white/10 bg-slate-900/60">
          <div className="mx-auto grid max-w-7xl gap-8 px-6 py-16 md:grid-cols-2 md:items-center">
            <div>
              <p className="text-sm font-bold uppercase tracking-[0.25em] text-yellow-400">sobre nosotros</p>
              <h2 className="mt-3 text-3xl font-black md:text-4xl">Voltzen Servicios Eléctricos</h2>
              <p className="mt-5 leading-7 text-slate-300">
                Nuestra propuesta es entregar confianza, buena presencia profesional y soluciones
                eléctricas claras para cada cliente. Buscamos que cada trabajo refleje seriedad,
                responsabilidad y compromiso con la seguridad.
              </p>
            </div>

            <div className="grid gap-4 sm:grid-cols-3">
              <div className="rounded-[1.5rem] border border-white/10 bg-slate-950 p-5">
                <div className="text-3xl">⚡</div>
                <h3 className="mt-3 font-bold">Rapidez</h3>
                <p className="mt-2 text-sm text-slate-300">Respuesta ágil y solución efectiva.</p>
              </div>
              <div className="rounded-[1.5rem] border border-white/10 bg-slate-950 p-5">
                <div className="text-3xl">🛠️</div>
                <h3 className="mt-3 font-bold">Calidad</h3>
                <p className="mt-2 text-sm text-slate-300">Trabajo limpio y bien ejecutado.</p>
              </div>
              <div className="rounded-[1.5rem] border border-white/10 bg-slate-950 p-5">
                <div className="text-3xl">🔒</div>
                <h3 className="mt-3 font-bold">Confianza</h3>
                <p className="mt-2 text-sm text-slate-300">Atención seria y profesional.</p>
              </div>
            </div>
          </div>
        </section>

        <section id="contacto" className="mx-auto max-w-7xl px-6 py-16 md:py-20">
          <div className="rounded-[2rem] border border-yellow-400/20 bg-gradient-to-br from-slate-900 to-slate-950 p-8 shadow-2xl shadow-black/30">
            <p className="text-sm font-bold uppercase tracking-[0.25em] text-yellow-400">contacto</p>
            <h2 className="mt-3 text-3xl font-black md:text-4xl">Hablemos de tu proyecto</h2>
            <p className="mt-4 max-w-2xl text-slate-300">
              Escríbenos por WhatsApp o visita nuestro Instagram para cotizaciones, consultas y más
              información sobre nuestros servicios.
            </p>

            <div className="mt-8 grid gap-4 md:grid-cols-2">
              <a
                href={whatsappLink}
                target="_blank"
                rel="noreferrer"
                className="rounded-[1.5rem] border border-white/10 bg-white/5 p-6 transition hover:border-yellow-400/40 hover:bg-white/10"
              >
                <div className="text-sm uppercase tracking-[0.2em] text-slate-400">WhatsApp</div>
                <div className="mt-2 text-2xl font-black text-white">+56 9 5537 9877</div>
              </a>

              <a
                href={instagramLink}
                target="_blank"
                rel="noreferrer"
                className="rounded-[1.5rem] border border-white/10 bg-white/5 p-6 transition hover:border-yellow-400/40 hover:bg-white/10"
              >
                <div className="text-sm uppercase tracking-[0.2em] text-slate-400">Instagram</div>
                <div className="mt-2 text-2xl font-black text-white">@voltzen.cl</div>
              </a>
            </div>
          </div>
        </section>
      </main>

      <footer className="border-t border-white/10 bg-slate-950">
        <div className="mx-auto flex max-w-7xl flex-col gap-3 px-6 py-6 text-sm text-slate-400 md:flex-row md:items-center md:justify-between">
          <p>© 2026 Voltzen Servicios Eléctricos.</p>
          <p>Diseño profesional para presentar tu negocio.</p>
        </div>
      </footer>
    </div>
  );
}
