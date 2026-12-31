# filigran_olusturucu

"""
Filigran Stüdyo - Fotoğraflara isim, logo veya imza ekleme uygulaması
Gereksinim:  pip install pillow
Çalıştırma:  python filigran_studyo.py
"""
import os
import sys
import tkinter as tk
from tkinter import ttk, filedialog, messagebox, colorchooser

from PIL import (Image, ImageChops, ImageDraw, ImageFilter, ImageFont,
                 ImageOps, ImageTk)

# ---------------------------------------------------------------- Tema
BG = "#0f1117"
PANEL = "#171a23"
CARD = "#1f2330"
HOVER = "#2a2f40"
ACCENT = "#7c5cff"
ACCENT_HOVER = "#9379ff"
TEXT = "#eef0f6"
MUTED = "#8b91a7"
SUCCESS = "#3ecf8e"
DANGER = "#ff6b6b"

UI = "Segoe UI" if sys.platform == "win32" else "Helvetica"

FILE_TYPES = [("Görseller", "*.jpg *.jpeg *.png *.webp *.bmp *.tif *.tiff"),
              ("Tüm dosyalar", "*.*")]

# Görünen ad -> olası font dosyaları (Windows, macOS, Linux)
FONT_CANDIDATES = {
    "Segoe UI": ["segoeui.ttf"],
    "Arial": ["arial.ttf", "Arial.ttf", "LiberationSans-Regular.ttf"],
    "Arial Kalın": ["arialbd.ttf", "Arial Bold.ttf", "LiberationSans-Bold.ttf"],
    "Times New Roman": ["times.ttf", "Times New Roman.ttf",
                        "LiberationSerif-Regular.ttf"],
    "Georgia": ["georgia.ttf", "Georgia.ttf"],
    "Impact": ["impact.ttf", "Impact.ttf"],
    "İmza - Segoe Script": ["segoesc.ttf"],
    "İmza - Ink Free": ["Inkfree.ttf"],
    "İmza - Gabriola": ["Gabriola.ttf"],
    "İmza - Brush Script": ["BRUSHSCI.TTF", "Brush Script.ttf"],
    "DejaVu Sans": ["DejaVuSans.ttf"],
    "DejaVu Serif": ["DejaVuSerif.ttf"],
}


def find_fonts():
    """Sistemde gerçekten bulunan fontları döndürür."""
    roots = [
        os.path.join(os.environ.get("WINDIR", r"C:\Windows"), "Fonts"),
        os.path.expandvars(r"%LOCALAPPDATA%\Microsoft\Windows\Fonts"),
        "/System/Library/Fonts", "/Library/Fonts",
        os.path.expanduser("~/Library/Fonts"),
        "/usr/share/fonts", os.path.expanduser("~/.fonts"),
    ]
    files = {}
    for root in roots:
        for folder, _, names in os.walk(root):
            for name in names:
                files.setdefault(name.lower(), os.path.join(folder, name))

    fonts = {}
    for label, candidates in FONT_CANDIDATES.items():
        for c in candidates:
            if c.lower() in files:
                fonts[label] = files[c.lower()]
                break
    return fonts


def load_font(path, size):
    if path:
        return ImageFont.truetype(path, size)
    try:
        return ImageFont.load_default(size)      # Pillow 10.1+
    except TypeError:
        return ImageFont.load_default()


def hex_to_rgb(value):
    return tuple(int(value[i:i + 2], 16) for i in (1, 3, 5))


def open_image(path):
    """Görseli açar, telefon fotoğraflarının yönünü düzeltir."""
    with Image.open(path) as src:
        cmyk = src.mode == "CMYK"
        img = ImageOps.exif_transpose(src)
        info = {"exif": img.getexif().tobytes(),
                "icc_profile": None if cmyk else src.info.get("icc_profile")}
        return img.convert("RGBA"), info


# ---------------------------------------------------------------- Filigran motoru
def render_text(s, target_w):
    text = s["text"].strip()
    if not text:
        return None
    probe = ImageDraw.Draw(Image.new("RGBA", (1, 1)))

    def measure(size):
        font = load_font(s["font_path"], size)
        stroke = max(1, size // 25) if s["outline"] else 0
        box = probe.multiline_textbbox((0, 0), text, font=font,
                                       stroke_width=stroke, align="center",
                                       spacing=size // 6)
        return font, stroke, box

    _, _, box = measure(100)
    size = max(6, min(2000, int(100 * target_w / max(1, box[2] - box[0]))))
    font, stroke, box = measure(size)
    pad = size // 4
    w = int(box[2] - box[0]) + pad * 2
    h = int(box[3] - box[1]) + pad * 2
    origin = (pad - box[0], pad - box[1])

    r, g, b = hex_to_rgb(s["color"])
    # Açık renk yazıya koyu, koyu renk yazıya açık kontur
    edge = (0, 0, 0) if (r * 299 + g * 587 + b * 114) / 1000 > 128 else (255, 255, 255)

    layer = Image.new("RGBA", (w, h), (r, g, b, 0))
    ImageDraw.Draw(layer).multiline_text(
        origin, text, font=font, fill=(r, g, b, 255), align="center",
        spacing=size // 6, stroke_width=stroke, stroke_fill=edge + (255,))
    return layer


def add_shadow(mark):
    blur = max(2, mark.width // 120)
    off = max(1, mark.width // 150)
    pad = blur * 3 + off
    canvas = Image.new("RGBA", (mark.width + pad * 2, mark.height + pad * 2))
    alpha = Image.new("L", canvas.size, 0)
    alpha.paste(mark.getchannel("A"), (pad + off, pad + off))
    alpha = alpha.filter(ImageFilter.GaussianBlur(blur)).point(lambda a: a * 3 // 4)
    canvas.putalpha(alpha)
    top = Image.new("RGBA", canvas.size)
    top.paste(mark, (pad, pad))
    return Image.alpha_composite(canvas, top)


def build_mark(s, base_w):
    """Ayarlara göre saydam filigran katmanını üretir."""
    target_w = max(8, int(base_w * s["size"] / 100))
    if s["mode"] == "Yazı":
        mark = render_text(s, target_w)
    else:
        src = s["logo"] if s["mode"] == "Logo" else s["signature"]
        if src is None:
            return None
        ratio = target_w / src.width
        mark = src.resize((target_w, max(1, int(src.height * ratio))),
                          Image.LANCZOS)
        if s["mode"] == "İmza":
            color = Image.new("RGBA", mark.size, hex_to_rgb(s["color"]) + (0,))
            color.putalpha(mark.getchannel("A"))
            mark = color
    if mark is None:
        return None
    if s["shadow"]:
        mark = add_shadow(mark)
    if s["angle"]:
        mark = mark.rotate(s["angle"], expand=True, resample=Image.BICUBIC)
    opacity = s["opacity"] / 100
    mark.putalpha(mark.getchannel("A").point(lambda a: int(a * opacity)))
    return mark


def apply_watermark(base, s):
    """(sonuç görseli, filigranın kutusu) döndürür."""
    mark = build_mark(s, base.width)
    if mark is None:
        return base.copy(), None
    layer = Image.new("RGBA", base.size)
    box = None
    if s["tile"]:
        gap = int(base.width * s["margin"] / 100) + max(10, base.width // 40)
        step_x, step_y = mark.width + gap, mark.height + gap
        for row, y in enumerate(range(0, base.height, step_y)):
            shift = -(step_x // 2) if row % 2 else 0
            for x in range(shift, base.width, step_x):
                layer.paste(mark, (x, y))
    else:
        if s["custom"]:
            x = int(s["custom"][0] * base.width - mark.width / 2)
            y = int(s["custom"][1] * base.height - mark.height / 2)
        else:
            ax, ay = s["anchor"]
            m = int(min(base.size) * s["margin"] / 100)
            x = int(m + (base.width - mark.width - 2 * m) * ax / 2)
            y = int(m + (base.height - mark.height - 2 * m) * ay / 2)
        layer.paste(mark, (x, y))
        box = (x, y, x + mark.width, y + mark.height)
    return Image.alpha_composite(base, layer), box


# ---------------------------------------------------------------- Özel bileşenler
class FlatButton(tk.Label):
    def __init__(self, master, text, command, primary=False, **kw):
        self.normal = ACCENT if primary else CARD
        self.hover = ACCENT_HOVER if primary else HOVER
        opts = dict(bg=self.normal, fg=TEXT, cursor="hand2", padx=14, pady=8,
                    font=(UI, 10, "bold" if primary else "normal"))
        opts.update(kw)
        super().__init__(master, text=text, **opts)
        self.command = command
        self.bind("<Enter>", lambda e: self.config(bg=self.hover))
        self.bind("<Leave>", lambda e: self.config(bg=self.normal))
        self.bind("<Button-1>", lambda e: self.command())

    def set_active(self, active):
        self.normal = ACCENT if active else CARD
        self.hover = ACCENT_HOVER if active else HOVER
        self.config(bg=self.normal)


class Slider(tk.Frame):
    def __init__(self, master, label, var, low, high, unit=""):
        super().__init__(master, bg=PANEL)
        self.var, self.low, self.high, self.unit = var, low, high, unit
        top = tk.Frame(self, bg=PANEL)
        top.pack(fill="x")
        tk.Label(top, text=label, bg=PANEL, fg=TEXT, font=(UI, 10)).pack(side="left")
        self.value = tk.Label(top, bg=PANEL, fg=MUTED, font=(UI, 9))
        self.value.pack(side="right")
        self.cv = tk.Canvas(self, height=22, bg=PANEL, highlightthickness=0,
                            cursor="hand2", takefocus=1)
        self.cv.pack(fill="x")
        self.cv.bind("<Configure>", lambda e: self.draw())
        self.cv.bind("<Button-1>", self.on_mouse)
        self.cv.bind("<B1-Motion>", self.on_mouse)
        self.cv.bind("<Left>", lambda e: self.set(self.var.get() - 1))
        self.cv.bind("<Right>", lambda e: self.set(self.var.get() + 1))
        var.trace_add("write", lambda *a: self.draw())

    def set(self, v):
        self.var.set(int(round(max(self.low, min(self.high, v)))))

    def on_mouse(self, e):
        self.cv.focus_set()
        ratio = (e.x - 9) / max(1, self.cv.winfo_width() - 18)
        self.set(self.low + ratio * (self.high - self.low))

    def draw(self):
        c, w = self.cv, self.cv.winfo_width()
        x = 9 + (w - 18) * (self.var.get() - self.low) / (self.high - self.low)
        c.delete("all")
        c.create_line(9, 11, w - 9, 11, fill=CARD, width=6, capstyle="round")
        c.create_line(9, 11, x, 11, fill=ACCENT, width=6, capstyle="round")
        c.create_oval(x - 8, 3, x + 8, 19, fill=TEXT, outline=ACCENT, width=2)
        self.value.config(text=f"{self.var.get()}{self.unit}")


class SignaturePad(tk.Toplevel):
    W, H, SCALE, PEN = 640, 260, 3, 4

    def __init__(self, master, on_done):
        super().__init__(master, bg=PANEL)
        self.title("İmzanı çiz")
        self.resizable(False, False)
        self.transient(master)
        self.on_done = on_done
        tk.Label(self, text="Fare veya kalemle beyaz alana imzanı at",
                 bg=PANEL, fg=MUTED, font=(UI, 10)).pack(pady=(14, 8))
        self.cv = tk.Canvas(self, width=self.W, height=self.H, bg="white",
                            highlightthickness=0, cursor="pencil")
        self.cv.pack(padx=18)
        self.cv.bind("<Button-1>", self.start)
        self.cv.bind("<B1-Motion>", self.move)
        row = tk.Frame(self, bg=PANEL)
        row.pack(fill="x", padx=18, pady=14)
        FlatButton(row, "Temizle", self.clear).pack(side="left")
        FlatButton(row, "İmzayı kullan", self.done, primary=True).pack(side="right")
        self.clear()
        self.wait_visibility()
        self.grab_set()

    def clear(self):
        self.cv.delete("all")
        self.img = Image.new("L", (self.W * self.SCALE, self.H * self.SCALE), 0)
        self.pen = ImageDraw.Draw(self.img)
        self.last = None

    def dot(self, x, y):
        r = self.PEN * self.SCALE / 2
        x, y = x * self.SCALE, y * self.SCALE
        self.pen.ellipse((x - r, y - r, x + r, y + r), fill=255)

    def start(self, e):
        self.last = (e.x, e.y)
        r = self.PEN / 2
        self.cv.create_oval(e.x - r, e.y - r, e.x + r, e.y + r, fill="black")
        self.dot(e.x, e.y)

    def move(self, e):
        if not self.last:
            return
        x0, y0 = self.last
        self.cv.create_line(x0, y0, e.x, e.y, width=self.PEN, fill="black",
                            capstyle="round")
        self.pen.line([(x0 * self.SCALE, y0 * self.SCALE),
                       (e.x * self.SCALE, e.y * self.SCALE)],
                      fill=255, width=self.PEN * self.SCALE)
        self.dot(e.x, e.y)
        self.last = (e.x, e.y)

    def done(self):
        box = self.img.getbbox()
        if not box:
            messagebox.showinfo("İmza boş", "Önce imzanı çizmelisin.", parent=self)
            return
        alpha = self.img.crop(box)
        sig = Image.new("RGBA", alpha.size, (0, 0, 0, 0))
        sig.putalpha(alpha)
        self.on_done(sig)
        self.destroy()


# ---------------------------------------------------------------- Ana uygulama
class App(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Filigran Stüdyo")
        self.geometry("1180x760")
        self.minsize(960, 620)
        self.configure(bg=BG)

        self.fonts = find_fonts()
        self.files = []
        self.index = -1
        self.preview_src = None      # küçültülmüş çalışma kopyası
        self.logo_raw = None
        self.logo = None
        self.signature = None
        self.custom = None           # sürüklenen konum (0-1 oranı)
        self.anchor = (2, 2)         # sağ alt
        self.view = (0, 0, 1)        # önizleme: x, y, ölçek
        self.mark_box = None
        self.pending = None
        self.exporting = False

        self.mode = tk.StringVar(value="Yazı")
        self.text = tk.StringVar(value="© Adın Soyadın")
        self.font_name = tk.StringVar(value=next(iter(self.fonts), "Varsayılan"))
        self.color = "#ffffff"
        self.size = tk.IntVar(value=30)
        self.opacity = tk.IntVar(value=70)
        self.angle = tk.IntVar(value=0)
        self.margin = tk.IntVar(value=3)
        self.quality = tk.IntVar(value=92)
        self.shadow = tk.BooleanVar(value=True)
        self.outline = tk.BooleanVar(value=False)
        self.tile = tk.BooleanVar(value=False)
        self.white_bg = tk.BooleanVar(value=False)
        self.fmt = tk.StringVar(value="Orijinal")

        self.setup_style()
        self.build_ui()

        for var in (self.text, self.font_name, self.size, self.opacity,
                    self.angle, self.margin, self.shadow, self.outline, self.tile):
            var.trace_add("write", lambda *a: self.schedule())
        self.bind("<Control-o>", lambda e: self.add_files())
        self.bind("<Control-s>", lambda e: self.export_current())
        self.bind("<Prior>", lambda e: self.select(self.index - 1))
        self.bind("<Next>", lambda e: self.select(self.index + 1))
        self.set_mode("Yazı")

    # ---------- Arayüz
    def setup_style(self):
        st = ttk.Style(self)
        st.theme_use("clam")
        st.configure("TCombobox", fieldbackground=CARD, background=CARD,
                     foreground=TEXT, arrowcolor=TEXT, bordercolor=CARD,
                     lightcolor=CARD, darkcolor=CARD, padding=6)
        st.map("TCombobox", fieldbackground=[("readonly", CARD)],
               foreground=[("readonly", TEXT)])
        st.configure("Vertical.TScrollbar", background=CARD, troughcolor=PANEL,
                     bordercolor=PANEL, arrowcolor=MUTED,
                     lightcolor=CARD, darkcolor=CARD)
        st.configure("Horizontal.TProgressbar", background=ACCENT,
                     troughcolor=CARD, bordercolor=CARD,
                     lightcolor=ACCENT, darkcolor=ACCENT)
        self.option_add("*TCombobox*Listbox.background", CARD)
        self.option_add("*TCombobox*Listbox.foreground", TEXT)
        self.option_add("*TCombobox*Listbox.selectBackground", ACCENT)

    def build_ui(self):
        header = tk.Frame(self, bg=PANEL, height=60)
        header.pack(fill="x")
        tk.Label(header, text="◆ Filigran Stüdyo", bg=PANEL, fg=TEXT,
                 font=(UI, 15, "bold")).pack(side="left", padx=18, pady=12)
        FlatButton(header, "Tümünü dışa aktar", self.export_all,
                   primary=True).pack(side="right", padx=(6, 18))
        FlatButton(header, "Bunu kaydet  (Ctrl+S)",
                   self.export_current).pack(side="right", padx=6)
        FlatButton(header, "＋ Fotoğraf ekle  (Ctrl+O)",
                   self.add_files).pack(side="right", padx=6)

        status = tk.Frame(self, bg=PANEL)
        status.pack(side="bottom", fill="x")
        self.status = tk.Label(status, text="Başlamak için fotoğraf ekle.",
                               bg=PANEL, fg=MUTED, font=(UI, 9), anchor="w")
        self.status.pack(side="left", padx=14, pady=6)
        self.progress = ttk.Progressbar(status, length=200)
        self.progress.pack(side="right", padx=14)

        body = tk.Frame(self, bg=BG)
        body.pack(fill="both", expand=True)
        self.build_sidebar(body)
        self.build_filelist(body)

        self.canvas = tk.Canvas(body, bg=BG, highlightthickness=0)
        self.canvas.pack(fill="both", expand=True, padx=12, pady=12)
        self.canvas.bind("<Configure>", lambda e: self.schedule())
        self.canvas.bind("<Button-1>", self.on_drag_start)
        self.canvas.bind("<B1-Motion>", self.on_drag)

    def build_sidebar(self, parent):
        outer = tk.Frame(parent, bg=PANEL, width=320)
        outer.pack(side="left", fill="y")
        outer.pack_propagate(False)
        cv = tk.Canvas(outer, bg=PANEL, highlightthickness=0)
        bar = ttk.Scrollbar(outer, command=cv.yview)
        side = tk.Frame(cv, bg=PANEL)
        win = cv.create_window(0, 0, window=side, anchor="nw")
        cv.configure(yscrollcommand=bar.set)
        bar.pack(side="right", fill="y")
        cv.pack(side="left", fill="both", expand=True)
        side.bind("<Configure>",
                  lambda e: cv.configure(scrollregion=cv.bbox("all")))
        cv.bind("<Configure>", lambda e: cv.itemconfig(win, width=e.width))

        def wheel(e):
            if str(e.widget).startswith(str(outer)) and \
                    side.winfo_height() > cv.winfo_height():
                up = e.num == 4 or e.delta > 0
                cv.yview_scroll(-2 if up else 2, "units")
        for seq in ("<MouseWheel>", "<Button-4>", "<Button-5>"):
            self.bind_all(seq, wheel)

        def section(title):
            tk.Label(side, text=title, bg=PANEL, fg=MUTED,
                     font=(UI, 9, "bold")).pack(anchor="w", padx=18, pady=(18, 6))
            box = tk.Frame(side, bg=PANEL)
            box.pack(fill="x", padx=18)
            return box

        # Filigran türü
        box = section("FİLİGRAN TÜRÜ")
        self.mode_buttons = {}
        for i, name in enumerate(("Yazı", "Logo", "İmza")):
            b = FlatButton(box, name, lambda n=name: self.set_mode(n))
            b.grid(row=0, column=i, sticky="ew", padx=2)
            box.columnconfigure(i, weight=1)
            self.mode_buttons[name] = b

        # Türe özel paneller
        self.content = tk.Frame(side, bg=PANEL)
        self.content.pack(fill="x", padx=18, pady=(10, 0))
        self.panels = {n: tk.Frame(self.content, bg=PANEL) for n in self.mode_buttons}

        p = self.panels["Yazı"]
        entry = tk.Entry(p, textvariable=self.text, bg=CARD, fg=TEXT, bd=0,
                         insertbackground=TEXT, font=(UI, 11),
                         highlightthickness=1, highlightbackground=CARD,
                         highlightcolor=ACCENT)
        entry.pack(fill="x", ipady=7)
        ttk.Combobox(p, textvariable=self.font_name, state="readonly",
                     values=list(self.fonts) or ["Varsayılan"]).pack(fill="x", pady=8)
        FlatButton(p, "Font dosyası seç…", self.pick_font).pack(fill="x")

        p = self.panels["Logo"]
        FlatButton(p, "Logo yükle (PNG önerilir)", self.pick_logo).pack(fill="x")
        self.check(p, "Beyaz arka planı kaldır", self.white_bg, self.prepare_logo)
        self.logo_label = tk.Label(p, text="Logo seçilmedi", bg=PANEL, fg=MUTED,
                                   font=(UI, 9), wraplength=270, justify="left")
        self.logo_label.pack(anchor="w")

        p = self.panels["İmza"]
        FlatButton(p, "✎ İmza çiz", lambda: SignaturePad(self, self.set_signature)
                   ).pack(fill="x")
        FlatButton(p, "Çizilen imzayı PNG kaydet",
                   self.save_signature).pack(fill="x", pady=(8, 0))

        # Görünüm
        box = section("GÖRÜNÜM")
        self.color_btn = tk.Label(box, cursor="hand2", pady=8, font=(UI, 10, "bold"))
        self.color_btn.pack(fill="x", pady=(0, 10))
        self.color_btn.bind("<Button-1>", lambda e: self.pick_color())
        self.update_color_button()
        for args in (("Boyut", self.size, 5, 100, "%"),
                     ("Opaklık", self.opacity, 5, 100, "%"),
                     ("Döndürme", self.angle, -90, 90, "°")):
            Slider(box, *args).pack(fill="x", pady=4)
        self.check(box, "Gölge", self.shadow)
        self.check(box, "Kontur (yalnızca yazı)", self.outline)

        # Konum
        box = section("KONUM")
        grid = tk.Frame(box, bg=PANEL)
        grid.pack()
        self.anchor_buttons = {}
        arrows = ("↖", "↑", "↗", "←", "●", "→", "↙", "↓", "↘")
        for i, arrow in enumerate(arrows):
            pos = (i % 3, i // 3)
            b = FlatButton(grid, arrow, lambda p=pos: self.set_anchor(p), width=3)
            b.grid(row=pos[1], column=pos[0], padx=2, pady=2)
            self.anchor_buttons[pos] = b
        self.anchor_buttons[self.anchor].set_active(True)
        tk.Label(box, text="Ya da filigranı önizlemede sürükle", bg=PANEL,
                 fg=MUTED, font=(UI, 9)).pack(pady=6)
        Slider(box, "Kenar boşluğu", self.margin, 0, 20, "%").pack(fill="x")
        self.check(box, "Tüm fotoğrafa döşe", self.tile)

        # Çıktı
        box = section("ÇIKTI")
        ttk.Combobox(box, textvariable=self.fmt, state="readonly",
                     values=["Orijinal", "JPEG", "PNG", "WEBP"]).pack(fill="x", pady=(0, 8))
        Slider(box, "JPEG / WEBP kalitesi", self.quality, 50, 100).pack(fill="x")
        tk.Frame(side, bg=PANEL, height=20).pack()

    def check(self, parent, text, var, command=None):
        tk.Checkbutton(parent, text=text, variable=var, command=command,
                       bg=PANEL, fg=TEXT, selectcolor=CARD, font=(UI, 10),
                       activebackground=PANEL, activeforeground=TEXT,
                       highlightthickness=0, bd=0, cursor="hand2"
                       ).pack(anchor="w", pady=4)

    def build_filelist(self, parent):
        right = tk.Frame(parent, bg=PANEL, width=200)
        right.pack(side="right", fill="y")
        right.pack_propagate(False)
        tk.Label(right, text="FOTOĞRAFLAR", bg=PANEL, fg=MUTED,
                 font=(UI, 9, "bold")).pack(anchor="w", padx=14, pady=(18, 6))
        row = tk.Frame(right, bg=PANEL)
        row.pack(side="bottom", fill="x", padx=12, pady=12)
        FlatButton(row, "Kaldır", self.remove_current).pack(fill="x", pady=3)
        FlatButton(row, "Listeyi temizle", self.clear_files).pack(fill="x", pady=3)
        self.listbox = tk.Listbox(right, bg=PANEL, fg=TEXT, bd=0, font=(UI, 10),
                                  selectbackground=ACCENT, selectforeground=TEXT,
                                  highlightthickness=0, activestyle="none",
                                  exportselection=False)
        self.listbox.pack(fill="both", expand=True, padx=12)
        self.listbox.bind("<<ListboxSelect>>", lambda e: self.on_list_select())

    # ---------- Ayar işlemleri
    def set_mode(self, name):
        self.mode.set(name)
        for n, b in self.mode_buttons.items():
            b.set_active(n == name)
            self.panels[n].pack_forget()
        self.panels[name].pack(fill="x")
        self.schedule()

    def set_anchor(self, pos):
        self.anchor, self.custom = pos, None
        for p, b in self.anchor_buttons.items():
            b.set_active(p == pos)
        self.schedule()

    def update_color_button(self):
        r, g, b = hex_to_rgb(self.color)
        fg = "#000000" if (r * 299 + g * 587 + b * 114) / 1000 > 128 else "#ffffff"
        self.color_btn.config(bg=self.color, fg=fg,
                              text=f"Renk: {self.color.upper()}")

    def pick_color(self):
        result = colorchooser.askcolor(self.color, title="Filigran rengi")[1]
        if result:
            self.color = result
            self.update_color_button()
            self.schedule()

    def pick_font(self):
        path = filedialog.askopenfilename(
            filetypes=[("Font dosyası", "*.ttf *.otf *.ttc")])
        if not path:
            return
        try:
            load_font(path, 20)
        except OSError as err:
            messagebox.showerror("Font açılamadı", str(err))
            return
        name = os.path.basename(path)
        self.fonts[name] = path
        for child in self.panels["Yazı"].winfo_children():
            if isinstance(child, ttk.Combobox):
                child.config(values=list(self.fonts))
        self.font_name.set(name)

    def pick_logo(self):
        path = filedialog.askopenfilename(filetypes=FILE_TYPES)
        if not path:
            return
        try:
            self.logo_raw = open_image(path)[0]
        except (OSError, ValueError, Image.DecompressionBombError) as err:
            messagebox.showerror("Logo açılamadı", str(err))
            return
        self.logo_label.config(text=os.path.basename(path))
        self.prepare_logo()

    def prepare_logo(self):
        if self.logo_raw is None:
            return
        img = self.logo_raw.copy()
        if self.white_bg.get():
            r, g, b, a = img.split()
            darkest = ImageChops.darker(ImageChops.darker(r, g), b)
            keep = darkest.point(lambda v: 0 if v > 235 else 255)
            img.putalpha(ImageChops.multiply(a, keep))
        box = img.getchannel("A").getbbox()
        self.logo = img.crop(box) if box else None
        self.schedule()

    def set_signature(self, image):
        self.signature = image
        if self.color.lower() == "#ffffff":
            self.say("İmza eklendi. Açık renkli fotoğrafta rengi değiştirebilirsin.")
        self.schedule()

    def save_signature(self):
        if self.signature is None:
            messagebox.showinfo("İmza yok", "Önce imzanı çiz.")
            return
        path = filedialog.asksaveasfilename(defaultextension=".png",
                                            filetypes=[("PNG", "*.png")])
        if path:
            color = Image.new("RGBA", self.signature.size, hex_to_rgb(self.color))
            color.putalpha(self.signature.getchannel("A"))
            try:
                color.save(path, "PNG")
                self.say("İmza kaydedildi.", SUCCESS)
            except OSError as err:
                messagebox.showerror("Kaydedilemedi", str(err))

    def settings(self):
        return {
            "mode": self.mode.get(), "text": self.text.get(),
            "font_path": self.fonts.get(self.font_name.get()),
            "color": self.color, "size": self.size.get(),
            "opacity": self.opacity.get(), "angle": self.angle.get(),
            "margin": self.margin.get(), "shadow": self.shadow.get(),
            "outline": self.outline.get(), "tile": self.tile.get(),
            "anchor": self.anchor, "custom": self.custom,
            "logo": self.logo, "signature": self.signature,
        }

    # ---------- Dosyalar
    def add_files(self):
        paths = filedialog.askopenfilenames(filetypes=FILE_TYPES)
        new = [p for p in paths if p not in self.files]
        if not new:
            return
        first = len(self.files)
        for p in new:
            self.files.append(p)
            self.listbox.insert("end", os.path.basename(p))
        self.say(f"{len(new)} fotoğraf eklendi.")
        self.select(first)

    def on_list_select(self):
        sel = self.listbox.curselection()
        if sel and sel[0] != self.index:
            self.select(sel[0])

    def select(self, i):
        if not 0 <= i < len(self.files):
            return
        try:
            img = open_image(self.files[i])[0]
        except (OSError, ValueError, Image.DecompressionBombError) as err:
            messagebox.showerror("Fotoğraf açılamadı", str(err))
            return
        img.thumbnail((1600, 1600), Image.LANCZOS)
        self.index, self.preview_src = i, img
        self.listbox.selection_clear(0, "end")
        self.listbox.selection_set(i)
        self.listbox.see(i)
        self.schedule()

    def remove_current(self):
        if self.index < 0:
            return
        i = self.index
        del self.files[i]
        self.listbox.delete(i)
        self.index, self.preview_src = -1, None
        if self.files:
            self.select(min(i, len(self.files) - 1))
        self.schedule()

    def clear_files(self):
        self.files.clear()
        self.listbox.delete(0, "end")
        self.index, self.preview_src = -1, None
        self.schedule()

    # ---------- Önizleme
    def schedule(self):
        """Art arda gelen değişiklikleri tek çizimde birleştirir."""
        if self.pending:
            self.after_cancel(self.pending)
        self.pending = self.after(30, self.render)

    def render(self):
        self.pending = None
        c = self.canvas
        cw, ch = c.winfo_width(), c.winfo_height()
        c.delete("all")
        if self.preview_src is None:
            c.create_text(cw / 2, ch / 2 - 18, text="🖼", fill=MUTED, font=(UI, 40))
            c.create_text(cw / 2, ch / 2 + 36, fill=MUTED, font=(UI, 13),
                          text="Fotoğraf eklemek için tıkla")
            return
        try:
            result, box = apply_watermark(self.preview_src, self.settings())
        except (OSError, ValueError) as err:
            self.say(f"Önizleme hatası: {err}", DANGER)
            return
        scale = min(cw / result.width, ch / result.height, 1)
        w = max(1, int(result.width * scale))
        h = max(1, int(result.height * scale))
        self.photo = ImageTk.PhotoImage(result.resize((w, h), Image.LANCZOS))
        x, y = (cw - w) // 2, (ch - h) // 2
        c.create_image(x, y, image=self.photo, anchor="nw")
        self.view = (x, y, scale)
        self.mark_box = box

    def on_drag_start(self, e):
        if self.preview_src is None:
            self.add_files()
            return
        ox, oy, scale = self.view
        px, py = (e.x - ox) / scale, (e.y - oy) / scale
        self.grab = (0, 0)
        if self.mark_box:
            x0, y0, x1, y1 = self.mark_box
            if x0 <= px <= x1 and y0 <= py <= y1:
                # tuttuğun noktadan sürükle, sıçrama olmasın
                self.grab = ((x0 + x1) / 2 - px, (y0 + y1) / 2 - py)
                return
        self.on_drag(e)

    def on_drag(self, e):
        if self.preview_src is None or self.tile.get():
            return
        ox, oy, scale = self.view
        px = (e.x - ox) / scale + self.grab[0]
        py = (e.y - oy) / scale + self.grab[1]
        w, h = self.preview_src.size
        self.custom = (min(1, max(0, px / w)), min(1, max(0, py / h)))
        for b in self.anchor_buttons.values():
            b.set_active(False)
        self.schedule()

    # ---------- Dışa aktarma
    def say(self, text, color=MUTED):
        self.status.config(text=text, fg=color)

    def ready(self):
        if self.exporting:
            return False
        if not self.files:
            messagebox.showinfo("Fotoğraf yok", "Önce fotoğraf ekle.")
            return False
        if build_mark(self.settings(), 800) is None:
            messagebox.showinfo("Filigran boş",
                                "Yazı gir, logo yükle veya imza çiz.")
            return False
        return True

    def output_ext(self, source):
        chosen = self.fmt.get()
        if chosen == "Orijinal":
            return os.path.splitext(source)[1].lower()
        return {"JPEG": ".jpg", "PNG": ".png", "WEBP": ".webp"}[chosen]

    def save_one(self, source, target, settings, quality):
        if os.path.exists(target) and os.path.samefile(source, target):
            raise ValueError("Orijinal fotoğrafın üzerine yazılamaz.")
        img, info = open_image(source)
        result = apply_watermark(img, settings)[0]
        ext = os.path.splitext(target)[1].lower()
        opts = {k: v for k, v in info.items() if v}
        if ext in (".jpg", ".jpeg", ".bmp"):
            flat = Image.new("RGB", result.size, "white")
            flat.paste(result, mask=result.getchannel("A"))
            result = flat
        if ext in (".jpg", ".jpeg", ".webp"):
            opts["quality"] = quality
        result.save(target, **opts)

    def export_current(self):
        if not self.ready():
            return
        source = self.files[self.index]
        stem = os.path.splitext(os.path.basename(source))[0]
        ext = self.output_ext(source)
        target = filedialog.asksaveasfilename(
            initialfile=f"{stem}_filigran{ext}", defaultextension=ext,
            filetypes=[("Görsel", "*.jpg *.jpeg *.png *.webp *.bmp *.tif *.tiff")])
        if not target:
            return
        try:
            self.save_one(source, target, self.settings(), self.quality.get())
            self.say(f"✓ Kaydedildi: {target}", SUCCESS)
        except Exception as err:
            messagebox.showerror("Kaydedilemedi", str(err))

    def export_all(self):
        if not self.ready():
            return
        folder = filedialog.askdirectory(title="Çıktı klasörünü seç")
        if not folder:
            return
        self.exporting = True
        jobs = list(self.files)
        settings, quality = self.settings(), self.quality.get()
        ext_for = {p: self.output_ext(p) for p in jobs}
        errors = []
        self.progress.config(maximum=len(jobs), value=0)

        def step(i):
            if i == len(jobs):
                self.exporting = False
                ok = len(jobs) - len(errors)
                self.say(f"✓ {ok}/{len(jobs)} fotoğraf kaydedildi: {folder}",
                         DANGER if errors else SUCCESS)
                if errors:
                    messagebox.showwarning("Bazı dosyalar kaydedilemedi",
                                           "\n".join(errors[:10]))
                return
            source = jobs[i]
            stem = os.path.splitext(os.path.basename(source))[0]
            target = os.path.join(folder, f"{stem}_filigran{ext_for[source]}")
            n = 2
            while os.path.exists(target):        # var olan dosyayı ezme
                target = os.path.join(folder,
                                      f"{stem}_filigran_{n}{ext_for[source]}")
                n += 1
            try:
                self.save_one(source, target, settings, quality)
            except Exception as err:
                errors.append(f"{os.path.basename(source)}: {err}")
            self.progress.config(value=i + 1)
            self.say(f"İşleniyor… {i + 1}/{len(jobs)}")
            self.after(10, step, i + 1)

        step(0)


if __name__ == "__main__":
    if sys.platform == "win32":
        try:                                  # yüksek DPI'da net görüntü
            import ctypes
            ctypes.windll.shcore.SetProcessDpiAwareness(1)
        except Exception:
            pass
    App().mainloop()
