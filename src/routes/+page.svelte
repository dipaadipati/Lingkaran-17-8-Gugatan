<script lang="ts">
    // Brave pink #E44C99
    // Hero Green #01A923
    // Resistance Blue #000072
    // Yellow #FFA500
    // Red #FF0000

    import type p5 from "p5";
    import { onDestroy, onMount } from "svelte";
    let p5Instance: p5 | null = null;

    interface Tuntutan {
        text: string;
        untuk?: string;
        status: "belum" | "proses" | "mundur" | "terpenuhi";
        deadline?: "1 minggu" | "1 tahun";
    }
    const tuntutan: Tuntutan[] = [
        {
            text: "Tarik TNI dari pengamanan sipil dan pastikan tidak ada kriminalisasi demonstran.",
            untuk: "Presiden Prabowo",
            status: "belum",
        },
        {
            text: "Bentuk Tim Investigasi Independen kasus Affan Kurniawan, Umar Amarudin, maupun semua korban kekerasan aparat selama demonstrasi 28-30 Agustus dengan mandat jelas dan transparan.",
            untuk: "Presiden Prabowo",
            status: "proses",
        },
        {
            text: "Bekukan kenaikan gaji/tunjangan anggota DPR dan batalkan fasilitas baru (termasuk pensiun).",
            untuk: "Dewan Perwakilan Rakyat",
            status: "proses",
        },
        {
            text: "Publikasikan transparansi anggaran (gaji, tunjangan, rumah, fasilitas DPR).",
            untuk: "Dewan Perwakilan Rakyat",
            status: "belum",
        },
        {
            text: "Dorong Badan Kehormatan DPR periksa anggota yang bermasalah (termasuk selidiki melalui KPK).",
            untuk: "Dewan Perwakilan Rakyat",
            status: "belum",
        },
        {
            text: "Pecat atau jatuhkan sanksi tegas kepada kader DPR yang tidak etis dan memicu kemarahan publik.",
            untuk: "Ketua Umum Partai Politik",
            status: "proses",
        },
        {
            text: "Umumkan komitmen partai untuk berpihak pada rakyat di tengah krisis.",
            untuk: "Ketua Umum Partai Politik",
            status: "belum",
        },
        {
            text: "Libatkan kader dalam ruang dialog publik bersama mahasiswa serta masyarakat sipil.",
            untuk: "Ketua Umum Partai Politik",
            status: "belum",
        },
        {
            text: "Bebaskan seluruh demonstran yang ditahan.",
            untuk: "Kepolisian Republik Indonesia",
            status: "belum",
        },
        {
            text: "Hentikan tindakan kekerasan polisi dan taati SOP pengendalian massa yang sudah tersedia.",
            untuk: "Kepolisian Republik Indonesia",
            status: "belum",
        },
        {
            text: "Tangkap dan proses hukum secara transparan anggota dan komandan yang melakukan dan memerintahkan tindakan kekerasan dan melanggar HAM.",
            untuk: "Kepolisian Republik Indonesia",
            status: "belum",
        },
        {
            text: "Segera kembali ke barak, hentikan keterlibatan dalam pengamanan sipil.",
            untuk: "Tentara Nasional Indonesia",
            status: "belum",
        },
        {
            text: "Tegakkan disiplin internal agar anggota TNI tidak mengambil alih fungsi Polri.",
            untuk: "Tentara Nasional Indonesia",
            status: "belum",
        },
        {
            text: "Komitmen publik TNI untuk tidak memasuki ruang sipil selama krisis demokrasi.",
            untuk: "Tentara Nasional Indonesia",
            status: "belum",
        },
        {
            text: "Pastikan upah layak untuk seluruh angkatan kerja (termasuk namun tidak terbatas pada guru, buruh, nakes, dan mitra ojol) di seluruh Indonesia.",
            untuk: "Kementerian Sektor Ekonomi",
            status: "belum",
        },
        {
            text: "Ambil langkah darurat untuk mencegah PHK massal dan lindungi buruh kontrak.",
            untuk: "Kementerian Sektor Ekonomi",
            status: "belum",
        },
        {
            text: "Buka dialog dengan serikat buruh untuk solusi upah minimum dan outsourcing.",
            untuk: "Kementerian Sektor Ekonomi",
            status: "belum",
        },

        // 1 tahun
        {
            text: "Bersihkan dan Reformasi DPR Besar-Besaran",
            status: "belum",
            deadline: "1 tahun",
        },
        {
            text: "Reformasi Partai Politik dan Kuatkan Pengawasan Eksekutif",
            status: "belum",
            deadline: "1 tahun",
        },
        {
            text: "Susun Rencana Reformasi Perpajakan yang Lebih Adil",
            status: "belum",
            deadline: "1 tahun",
        },
        {
            text: "Sahkan dan Tegakkan UU Perampasan Aset Koruptor",
            status: "belum",
            deadline: "1 tahun",
        },
        {
            text: "Reformasi Kepemimpinan dan Sistem di Kepolisian agar Profesional dan Humanis",
            status: "belum",
            deadline: "1 tahun",
        },
        {
            text: "TNI Kembali ke Barak, Tanpa Pengecualian",
            status: "belum",
            deadline: "1 tahun",
        },
        {
            text: "Perkuat Komnas HAM dan Lembaga Pengawas Independen",
            status: "belum",
            deadline: "1 tahun",
        },
        {
            text: "Tinjau Ulang Kebijakan Sektor Ekonomi & Ketenagakerjaan",
            status: "belum",
            deadline: "1 tahun",
        },
    ];
    let centerX = 0;
    let centerY = 0;

    const baseRadius = 500 / 2; // radius lingkaran pertama
    const radiusStep = 50 / 2; // jarak antar lingkaran
    const textPadding = 1; // jarak teks dari tepi lingkaran

    // Fungsi untuk menghasilkan data posisi karakter untuk setiap tuntutan
    function getCircleTextData() {
        return tuntutan.map((t, i) => {
            const radius = baseRadius + i * radiusStep - textPadding;
            const chars = Array.from(t.text);
            const angleStep = (2 * Math.PI) / chars.length;
            const startAngle = -Math.PI / 2; // mulai dari atas
            return {
                chars: chars.map((char, j) => ({
                    char,
                    x: centerX + Math.cos(startAngle + j * angleStep) * radius,
                    y: centerY + Math.sin(startAngle + j * angleStep) * radius,
                    rotate:
                        ((startAngle + j * angleStep + Math.PI / 2) * 180) /
                        Math.PI,
                })),
                color: "#000072",
            };
        });
    }
    $: circleTextData = getCircleTextData();

    onMount(async () => {
        const p5Module = await import("p5");
        const p5 = p5Module.default;

        const speed = 20;

        let diameter = 50;
        let bola: {
            pos: p5.Vector;
            vel: p5.Vector;
            color: string;
        };
        let lingkaran: {
            diameter: number;
            pos: p5.Vector;
            color: string;
        }[] = [];

        const sketch = (p: p5) => {
            p.setup = () => {
                p.createCanvas(p.windowWidth, p.windowHeight);
                centerX = p.windowWidth / 2;
                centerY = p.windowHeight / 2;
                bola = {
                    pos: p.createVector(p.width / 2, p.height / 2),
                    vel: p5.Vector.random2D().mult(speed),
                    color: "#E44C99",
                };
                for (let i = 0; i < tuntutan.length; i++) {
                    if (tuntutan[i].status === "terpenuhi") continue;
                    // lingkaran sebagai dinding yang memantulkan bola
                    lingkaran.push({
                        diameter: 500 + i * 50,
                        pos: p.createVector(p.width / 2, p.height / 2),
                        color:
                            tuntutan[i].deadline === "1 tahun"
                                ? "#01A923"
                                : tuntutan[i].status === "belum"
                                  ? "#E44C99"
                                  : tuntutan[i].status === "proses"
                                    ? "#FFA500"
                                    : tuntutan[i].status === "mundur"
                                      ? "#FF0000"
                                      : "#000072",
                    });
                }
            };

            p.draw = () => {
                p.background("#000072");

                // gambar lingkaran
                lingkaran.forEach((l, i) => {
                    p.noFill();
                    p.stroke(l.color);
                    p.strokeWeight(20);
                    p.ellipse(l.pos.x, l.pos.y, l.diameter, l.diameter);
                });

                // pantulan bola disetiap sudut
                if (
                    bola.pos.x <= diameter / 2 ||
                    bola.pos.x >= p.width - diameter / 2
                ) {
                    bola.vel.x *= -1;
                }
                if (
                    bola.pos.y <= diameter / 2 ||
                    bola.pos.y >= p.height - diameter / 2
                ) {
                    bola.vel.y *= -1;
                }
                // pantulan bola di lingkaran
                for (let idx = 0; idx < lingkaran.length; idx++) {
                    if (tuntutan[idx].status === "terpenuhi") continue;
                    const l = lingkaran[idx];
                    let jarak = p.dist(
                        bola.pos.x,
                        bola.pos.y,
                        l.pos.x,
                        l.pos.y,
                    );
                    let batas = l.diameter / 2 - diameter / 2;
                    if (jarak >= batas) {
                        // Hitung normal dan refleksi
                        let normal = p5.Vector.sub(bola.pos, l.pos).normalize();
                        let dot = bola.vel.dot(normal);
                        // Gunakan normal yang sudah di-copy, jangan diubah langsung
                        let refleksi = p5.Vector.sub(
                            bola.vel,
                            normal.copy().mult(2 * dot),
                        );
                        let angleOffset = p.random(-0.15, 0.15);
                        refleksi.rotate(angleOffset);
                        bola.vel = refleksi;

                        // Paksa posisi bola tepat di batas lingkaran
                        bola.pos = p5.Vector.add(
                            l.pos,
                            p5.Vector.sub(bola.pos, l.pos)
                                .normalize()
                                .mult(batas),
                        );
                        break; // hanya satu pantulan per frame
                    }
                }
                bola.pos.add(bola.vel);

                // gambar bola
                p.fill(bola.color);
                p.noStroke();
                p.ellipse(bola.pos.x, bola.pos.y, diameter, diameter);
            };

            p.windowResized = () => {
                p.resizeCanvas(p.windowWidth, p.windowHeight);
                centerX = p.windowWidth / 2;
                centerY = p.windowHeight / 2;
                // reset posisi bola ke tengah
                bola.pos = p.createVector(p.width / 2, p.height / 2);
                // reset posisi lingkaran ke tengah
                lingkaran.forEach((l) => {
                    l.pos = p.createVector(p.width / 2, p.height / 2);
                });
            };
        };

        p5Instance = new p5(sketch, document.getElementById("p5-container")!);
    });

    onDestroy(() => {
        if (p5Instance) {
            p5Instance.remove(); // Ini akan menghapus canvas dan event p5
            p5Instance = null;
        }
    });
</script>

<main class="w-screen h-screen overflow-hidden relative">
    <div
        class="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 text-[#E44C99] flex flex-col justify-center tuntutan-text"
        style="font-size: 5dvh; font-weight: bold;"
    >
        <span>17+8</span>
        <span>TUNTUTAN</span>
        <span>RAKYAT</span>
        <span
            class="text-[#01A923]"
            style="font-size: 2dvh; font-weight: bold;"
        >
            Transparansi. Reformasi. Empati.
        </span>
    </div>
    <div id="p5-container"></div>
    <div
        class="circle-text-container"
        style="position:absolute; left:50%; top:50%; pointer-events:none;"
    >
        {#each circleTextData as t}
            {#each t.chars as c}
                <span
                    class="circle-char"
                    style="
                        position:absolute;
                        left:{c.x}px;
                        top:{c.y}px;
                        transform:translate(-50%,-50%) rotate({c.rotate}deg);
                        color:{t.color};
                        font-size:16px;
                    ">{c.char}</span
                >
            {/each}
        {/each}
    </div>
</main>

<style>
    .tuntutan-text span {
        line-height: 1;
    }
</style>
