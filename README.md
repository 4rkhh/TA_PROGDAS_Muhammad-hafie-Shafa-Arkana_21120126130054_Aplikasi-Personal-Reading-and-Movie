# TA_PROGDAS_Muhammad-hafie-Shafa-Arkana_21120126130054_Aplikasi-Personal-Reading-and-Movie
Aplikasi untuk melacak aktivitas membaca buku dan menonton film
"""
MyMedia Journal

Modul praktikum yang diterapkan:
  Modul 2 (Pengkondisian)  : validasi input, status otomatis, filter daftar
  Modul 3 (Perulangan)     : for untuk mengisi tabel dan menghitung statistik
  Modul 4 (Function/Method): fungsi bantu dan method di setiap class
  Modul 5 (OOP I)          : class Buku, Film, Jurnal, JournalApp
  Modul 6 (OOP II)         : inheritance (MediaItem) dan polymorphism (ringkasan)
  Modul 8 (GUI)            : antarmuka Tkinter dengan sidebar
"""
import json
import os
import tkinter as tk
import uuid
from datetime import date
from tkinter import messagebox, ttk

# Warna & konstanta
BG_COLOR = "#0B0B10"        # latar utama (hitam)
SIDEBAR_COLOR = "#101018"
CARD_COLOR = "#16161F"
FIELD_COLOR = "#0E0E14"
HOVER_COLOR = "#1A1A26"
HERO_COLOR = "#1D1838"
TEXT_COLOR = "#F2F2F7"
MUTED_COLOR = "#8E8EA0"
LINE_COLOR = "#262633"
ACCENT_COLOR = "#7C5CFF"    # violet
ACCENT_DARK = "#B3CFE5" #
CYAN_COLOR = "#22D3EE"
PINK_COLOR = "#4A7FA7" #
GREEN_COLOR = "#34D399"
AMBER_COLOR = "#FBBF24"
RED_COLOR = "#F43F5E"
RED_DARK = "#E11D48"

FILE_DATA = os.path.join(os.path.dirname(os.path.abspath(__file__)), "mymedia_data.json")
GENRE_BUKU = ["Fiction", "Non-Fiction", "Fantasy", "Science", "History", "Biography",
              "Self-Improvement", "Technology", "Other"]
GENRE_FILM = ["Action", "Drama", "Comedy", "Horror", "Sci-Fi", "Animation",
              "Documentary", "Romance", "Thriller", "Other"]
STATUS_BUKU = ["To Read", "Currently Reading", "Completed"]
STATUS_FILM = ["Want to Watch", "Watching", "Watched"]


# Modul 4: fungsi
def validasi_angka(teks, nama, minimum, maksimum):
    """Ubah teks menjadi bilangan bulat dan pastikan berada dalam rentang."""
    try:
        nilai = int(str(teks).strip())
    except ValueError:
        raise ValueError(f"{nama} must be a whole number.")
    if nilai < minimum or nilai > maksimum:
        raise ValueError(f"{nama} must be between {minimum} and {maksimum}.")
    return nilai


# Modul 5 & 6: class
class MediaItem:
    """Class induk untuk semua jenis media."""

    def __init__(self, judul, genre, status, id_item=None, ditambahkan=None):
        self.id = id_item or uuid.uuid4().hex[:8]
        self.judul = judul
        self.genre = genre
        self.status = status
        self.ditambahkan = ditambahkan or date.today().isoformat()

    def ringkasan(self):
        return f"{self.judul} ({self.genre}) - {self.status}"

    def ke_dict(self):
        return {"id": self.id, "judul": self.judul, "genre": self.genre,
                "status": self.status, "ditambahkan": self.ditambahkan}


class Buku(MediaItem):
    def __init__(self, judul, penulis, genre, total_halaman, halaman_terakhir=0,
                 status="To Read", **kwargs):
        super().__init__(judul, genre, status, **kwargs)
        self.penulis = penulis
        self.total_halaman = total_halaman
        self.halaman_terakhir = halaman_terakhir

    def persen(self):
        if self.total_halaman <= 0:
            return 0
        return round(self.halaman_terakhir / self.total_halaman * 100)

    def perbarui_halaman(self, halaman):
        if halaman < 0 or halaman > self.total_halaman:
            raise ValueError(f"Page must be between 0 and {self.total_halaman}.")
        self.halaman_terakhir = halaman
        if halaman == self.total_halaman:
            self.status = "Completed"
        elif halaman > 0:
            self.status = "Currently Reading"
        else:
            self.status = "To Read"

    def ubah_status(self, status):
        self.status = status
        if status == "Completed":
            self.halaman_terakhir = self.total_halaman
        elif status == "To Read":
            self.halaman_terakhir = 0

    def ringkasan(self):  # polymorphism
        return (f"{self.judul} by {self.penulis} - "
                f"{self.halaman_terakhir}/{self.total_halaman} pages ({self.persen()}%)")

    def ke_dict(self):
        data = super().ke_dict()
        data.update({"penulis": self.penulis, "total_halaman": self.total_halaman,
                     "halaman_terakhir": self.halaman_terakhir})
        return data


class Film(MediaItem):
    def __init__(self, judul, genre, tahun, status="Want to Watch", rating=0,
                 ulasan="", tanggal_ditonton="", **kwargs):
        super().__init__(judul, genre, status, **kwargs)
        self.tahun = tahun
        self.rating = rating
        self.ulasan = ulasan
        self.tanggal_ditonton = tanggal_ditonton

    def bintang(self):
        if self.rating == 0:
            return "Not rated"
        return "★" * self.rating + "☆" * (5 - self.rating)

    def ubah_status(self, status):
        self.status = status
        if status == "Watched":
            if not self.tanggal_ditonton:
                self.tanggal_ditonton = date.today().isoformat()
        else:
            self.tanggal_ditonton = ""

    def beri_penilaian(self, rating, ulasan):
        if rating < 0 or rating > 5:
            raise ValueError("Rating must be between 0 and 5.")
        self.rating = rating
        self.ulasan = ulasan

    def ringkasan(self):  # polymorphism
        return f"{self.judul} ({self.tahun}) - {self.bintang()}"

    def ke_dict(self):
        data = super().ke_dict()
        data.update({"tahun": self.tahun, "rating": self.rating, "ulasan": self.ulasan,
                     "tanggal_ditonton": self.tanggal_ditonton})
        return data


def buku_dari_dict(d):
    return Buku(d["judul"], d["penulis"], d["genre"], d["total_halaman"],
                d.get("halaman_terakhir", 0), d.get("status", "To Read"),
                id_item=d.get("id"), ditambahkan=d.get("ditambahkan"))


def film_dari_dict(d):
    return Film(d["judul"], d["genre"], d["tahun"], d.get("status", "Want to Watch"),
                d.get("rating", 0), d.get("ulasan", ""), d.get("tanggal_ditonton", ""),
                id_item=d.get("id"), ditambahkan=d.get("ditambahkan"))


class Jurnal:
    """Menyimpan seluruh data dan menyimpannya ke file JSON."""

    def __init__(self):
        self.buku = []
        self.film = []
        self.muat()

    def ke_dict(self):
        return {"buku": [b.ke_dict() for b in self.buku],
                "film": [f.ke_dict() for f in self.film]}

    def simpan(self):
        try:
            with open(FILE_DATA, "w", encoding="utf-8") as f:
                json.dump(self.ke_dict(), f, ensure_ascii=False, indent=2)
        except OSError as e:
            messagebox.showerror("Save failed", str(e))

    def muat(self):
        if not os.path.exists(FILE_DATA):
            return
        try:
            with open(FILE_DATA, encoding="utf-8") as f:
                data = json.load(f)
            self.buku = [buku_dari_dict(d) for d in data.get("buku", [])]
            self.film = [film_dari_dict(d) for d in data.get("film", [])]
        except (OSError, ValueError, KeyError):
            self.buku, self.film = [], []

    def jumlah_review(self):
        total = 0
        for f in self.film:
            if f.ulasan.strip() != "":
                total += 1
        return total


# Modul 8: GUI
TAG_STATUS = {"Completed": "done", "Watched": "done",
              "Currently Reading": "active", "Watching": "active",
              "To Read": "wait", "Want to Watch": "wait"}


class JournalApp:
    def __init__(self, root):
        self.root = root
        self.jurnal = Jurnal()
        self.halaman_aktif = ""
        root.title("MyMedia Journal")
        root.geometry("1040x680")
        root.minsize(980, 640)
        root.configure(bg=BG_COLOR)
        self.setup_style()

        # SIDEBAR
        self.sidebar = tk.Frame(root, bg=SIDEBAR_COLOR, width=230)
        self.sidebar.pack(side="left", fill="y")
        self.sidebar.pack_propagate(False)
        logo = tk.Frame(self.sidebar, bg=SIDEBAR_COLOR)
        logo.pack(anchor="w", padx=24, pady=(32, 28))
        tk.Label(logo, text="MyMedia", font=("Georgia", 24, "bold"), bg=SIDEBAR_COLOR,
                 fg=TEXT_COLOR).pack(anchor="w")
        tk.Label(logo, text="Journal", font=("Georgia", 24, "bold"), bg=SIDEBAR_COLOR,
                 fg=ACCENT_COLOR).pack(anchor="w")
        tk.Label(logo, text="Books & movies tracker", font=("Segoe UI", 9), bg=SIDEBAR_COLOR,
                 fg=MUTED_COLOR).pack(anchor="w", pady=(4, 0))
        self.menu_items = {}
        for nama, ikon in (("Dashboard", "⌂"), ("My Books", "▤"), ("My Movies", "▶"), ("Review", "★")):
            self.create_menu(nama, ikon)
        tk.Label(self.sidebar, text="Praktikum Pemrograman Dasar 2026", font=("Segoe UI", 8),
                 bg=SIDEBAR_COLOR, fg=MUTED_COLOR).pack(side="bottom", pady=16)

        # MAIN CONTENT
        self.content = tk.Frame(root, bg=BG_COLOR)
        self.content.pack(side="right", fill="both", expand=True, padx=30, pady=25)
        self.pages = {}
        self.build_dashboard()
        self.build_books()
        self.build_movies()
        self.build_review()
        self.show_page("Dashboard")

    # style dan widget bantu
    def setup_style(self):
        style = ttk.Style()
        style.theme_use("clam")
        style.configure("Treeview", background=CARD_COLOR, fieldbackground=CARD_COLOR,
                        foreground=TEXT_COLOR, rowheight=28, font=("Segoe UI", 10),
                        borderwidth=0, bordercolor=CARD_COLOR)
        style.configure("Treeview.Heading", background="#1E1E2A", foreground="#C9C2FF",
                        font=("Segoe UI", 10, "bold"), relief="flat", borderwidth=0)
        style.map("Treeview", background=[("selected", ACCENT_COLOR)],
                  foreground=[("selected", "white")])
        style.map("Treeview.Heading", background=[("active", LINE_COLOR)])
        style.configure("Cyan.Horizontal.TProgressbar", background=CYAN_COLOR,
                        troughcolor=LINE_COLOR, borderwidth=0, lightcolor=CYAN_COLOR,
                        darkcolor=CYAN_COLOR)
        style.configure("Vertical.TScrollbar", background=LINE_COLOR, troughcolor=CARD_COLOR,
                        bordercolor=CARD_COLOR, arrowcolor=MUTED_COLOR, lightcolor=LINE_COLOR,
                        darkcolor=LINE_COLOR)
        style.configure("TCombobox", fieldbackground=FIELD_COLOR, background=LINE_COLOR,
                        foreground=TEXT_COLOR, arrowcolor=TEXT_COLOR, bordercolor=LINE_COLOR,
                        lightcolor=LINE_COLOR, darkcolor=LINE_COLOR)
        style.map("TCombobox", fieldbackground=[("readonly", FIELD_COLOR)],
                  foreground=[("readonly", TEXT_COLOR)],
                  selectbackground=[("readonly", FIELD_COLOR)],
                  selectforeground=[("readonly", TEXT_COLOR)])
        style.configure("TSpinbox", fieldbackground=FIELD_COLOR, background=LINE_COLOR,
                        foreground=TEXT_COLOR, arrowcolor=TEXT_COLOR, bordercolor=LINE_COLOR,
                        insertcolor=TEXT_COLOR)
        self.root.option_add("*TCombobox*Listbox.background", CARD_COLOR)
        self.root.option_add("*TCombobox*Listbox.foreground", TEXT_COLOR)
        self.root.option_add("*TCombobox*Listbox.selectBackground", ACCENT_COLOR)
        self.root.option_add("*TCombobox*Listbox.selectForeground", "white")

    def create_menu(self, nama, ikon):
        baris = tk.Frame(self.sidebar, bg=SIDEBAR_COLOR)
        baris.pack(fill="x", pady=2)
        garis = tk.Frame(baris, bg=SIDEBAR_COLOR, width=4)
        garis.pack(side="left", fill="y")
        tombol = tk.Button(baris, text=f"  {ikon}   {nama}", font=("Segoe UI", 11),
                           bg=SIDEBAR_COLOR, fg="#B4B4C4", activebackground=HOVER_COLOR,
                           activeforeground=TEXT_COLOR, relief="flat", bd=0, anchor="w",
                           padx=18, pady=12, cursor="hand2",
                           command=lambda n=nama: self.show_page(n))
        tombol.pack(side="left", fill="x", expand=True)
        tombol.bind("<Enter>", lambda e, n=nama: self.hover_menu(n, True))
        tombol.bind("<Leave>", lambda e, n=nama: self.hover_menu(n, False))
        self.menu_items[nama] = (garis, tombol)

    def hover_menu(self, nama, masuk):
        if nama != self.halaman_aktif:
            self.menu_items[nama][1].config(bg=HOVER_COLOR if masuk else SIDEBAR_COLOR)

    def show_page(self, nama):
        self.halaman_aktif = nama
        for halaman in self.pages.values():
            halaman.pack_forget()
        self.pages[nama].pack(fill="both", expand=True)
        for label, (garis, tombol) in self.menu_items.items():
            aktif = label == nama
            garis.config(bg=ACCENT_COLOR if aktif else SIDEBAR_COLOR)
            tombol.config(bg="#1B1730" if aktif else SIDEBAR_COLOR,
                          fg=TEXT_COLOR if aktif else "#B4B4C4")
        self.refresh_all()

    def new_page(self, nama, judul, subjudul):
        frame = tk.Frame(self.content, bg=BG_COLOR)
        self.pages[nama] = frame
        tk.Label(frame, text=judul, font=("Georgia", 22, "bold"), bg=BG_COLOR,
                 fg=TEXT_COLOR).pack(anchor="w")
        tk.Label(frame, text=subjudul, font=("Georgia", 11), bg=BG_COLOR,
                 fg=MUTED_COLOR).pack(anchor="w")
        tk.Frame(frame, bg=ACCENT_COLOR, height=3, width=56).pack(anchor="w", pady=(8, 0))
        return frame

    def make_card(self, parent):
        return tk.Frame(parent, bg=CARD_COLOR, padx=18, pady=14,
                        highlightbackground=LINE_COLOR, highlightthickness=1)

    def make_button(self, parent, teks, perintah, warna=ACCENT_COLOR, hover=ACCENT_DARK):
        tombol = tk.Button(parent, text=teks, command=perintah, font=("Segoe UI", 10, "bold"),
                           bg=warna, fg="white", activebackground=hover,
                           activeforeground="white", relief="flat", bd=0, padx=14, pady=5,
                           cursor="hand2")
        tombol.bind("<Enter>", lambda e: tombol.config(bg=hover))
        tombol.bind("<Leave>", lambda e: tombol.config(bg=warna))
        return tombol

    def make_entry(self, parent, lebar):
        return tk.Entry(parent, width=lebar, bg=FIELD_COLOR, fg=TEXT_COLOR,
                        insertbackground=TEXT_COLOR, relief="flat", font=("Segoe UI", 10),
                        highlightthickness=1, highlightbackground=LINE_COLOR,
                        highlightcolor=ACCENT_COLOR)

    def label(self, parent, teks, muted=True, **kw):
        return tk.Label(parent, text=teks, bg=CARD_COLOR, font=("Segoe UI", 9 if muted else 10),
                        fg=MUTED_COLOR if muted else TEXT_COLOR, **kw)

    def entry_field(self, parent, teks, kolom, lebar):
        self.label(parent, teks).grid(row=0, column=kolom, sticky="w", padx=(0, 10))
        entry = self.make_entry(parent, lebar)
        entry.grid(row=1, column=kolom, sticky="w", padx=(0, 10), ipady=3)
        return entry

    def combo_field(self, parent, teks, kolom, nilai, lebar, bisa_ketik=False):
        self.label(parent, teks).grid(row=0, column=kolom, sticky="w", padx=(0, 10))
        combo = ttk.Combobox(parent, values=nilai, width=lebar,
                             state="normal" if bisa_ketik else "readonly")
        combo.current(0)
        combo.grid(row=1, column=kolom, sticky="w", padx=(0, 10), ipady=2)
        return combo

    def make_table(self, parent, kolom, lebar, tinggi):
        wadah = tk.Frame(parent, bg=CARD_COLOR)
        tabel = ttk.Treeview(wadah, columns=kolom, show="headings", selectmode="browse",
                             height=tinggi)
        for nama, w in zip(kolom, lebar):
            tabel.heading(nama, text=nama)
            tabel.column(nama, width=w, anchor="w")
        tabel.tag_configure("odd", background=CARD_COLOR)
        tabel.tag_configure("even", background="#1B1B26")
        tabel.tag_configure("done", foreground=GREEN_COLOR)
        tabel.tag_configure("active", foreground=CYAN_COLOR)
        tabel.tag_configure("wait", foreground=AMBER_COLOR)
        gulir = ttk.Scrollbar(wadah, orient="vertical", command=tabel.yview)
        tabel.configure(yscrollcommand=gulir.set)
        tabel.pack(side="left", fill="both", expand=True)
        gulir.pack(side="right", fill="y")
        wadah.pack(fill="both", expand=True, pady=(8, 0))
        return tabel

    def filter_bar(self, parent, nilai, perintah):
        baris = tk.Frame(parent, bg=CARD_COLOR)
        baris.pack(fill="x", pady=(10, 0))
        self.label(baris, "Show status:").pack(side="left")
        combo = ttk.Combobox(baris, values=["All"] + nilai, state="readonly", width=18)
        combo.current(0)
        combo.pack(side="left", padx=8)
        combo.bind("<<ComboboxSelected>>", lambda e: perintah())
        return combo

    def selected_item(self, tabel, daftar):
        pilihan = tabel.selection()
        if not pilihan:
            messagebox.showinfo("Select an item", "Select an item from the list first.")
            return None
        for item in daftar:
            if item.id == pilihan[0]:
                return item
        return None

    def save_and_refresh(self):
        self.jurnal.simpan()
        self.refresh_all()

    # halaman dashboard
    def build_dashboard(self):
        page = self.new_page("Dashboard", "Welcome to MyMedia Journal",
                             "Manage your reading and movie journey.")
        card_frame = tk.Frame(page, bg=BG_COLOR)
        card_frame.pack(fill="x", pady=(22, 14))
        self.val_books = self.create_card(card_frame, "Total Books", ACCENT_COLOR, "▤")
        self.val_movies = self.create_card(card_frame, "Total Movies", CYAN_COLOR, "▶")
        self.val_reviews = self.create_card(card_frame, "Total Reviews", PINK_COLOR, "★")

        hero = tk.Frame(page, bg=HERO_COLOR, padx=24, pady=20,
                        highlightbackground=ACCENT_DARK, highlightthickness=1)
        hero.pack(fill="x", pady=6)
        tk.Label(hero, text="Your Personal Media Collection", font=("Georgia", 16, "bold"),
                 bg=HERO_COLOR, fg=TEXT_COLOR).pack(anchor="w")
        tk.Label(hero, text="Keep track of your favorite books, movies, and reviews in one place.",
                 font=("Segoe UI", 10), bg=HERO_COLOR, fg="#B8B0F0", wraplength=650,
                 justify="left").pack(anchor="w", pady=(6, 12))
        tombol = tk.Frame(hero, bg=HERO_COLOR)
        tombol.pack(anchor="w")
        self.make_button(tombol, "+  Add book", lambda: self.show_page("My Books")).pack(side="left")
        self.make_button(tombol, "+  Add movie", lambda: self.show_page("My Movies"),
                         warna="#0EA5C4", hover="#0B87A0").pack(side="left", padx=10)

        progress = self.make_card(page)
        progress.pack(fill="x", pady=6)
        tk.Label(progress, text="In progress", font=("Georgia", 14, "bold"), bg=CARD_COLOR,
                 fg=TEXT_COLOR).pack(anchor="w")
        self.frame_progress = tk.Frame(progress, bg=CARD_COLOR)
        self.frame_progress.pack(fill="x", pady=(8, 0))

    def create_card(self, parent, judul, warna, ikon):
        card = tk.Frame(parent, bg=CARD_COLOR, highlightbackground=LINE_COLOR, highlightthickness=1)
        card.pack(side="left", fill="both", expand=True, padx=8)
        tk.Frame(card, bg=warna, height=4).pack(fill="x")
        isi = tk.Frame(card, bg=CARD_COLOR, padx=22, pady=16)
        isi.pack(fill="both", expand=True)
        atas = tk.Frame(isi, bg=CARD_COLOR)
        atas.pack(fill="x")
        tk.Label(atas, text=ikon, font=("Segoe UI", 14), bg=CARD_COLOR, fg=warna).pack(side="left")
        tk.Label(atas, text=judul, font=("Segoe UI", 11), bg=CARD_COLOR,
                 fg=MUTED_COLOR).pack(side="left", padx=8)
        nilai = tk.Label(isi, text="0", font=("Georgia", 30, "bold"), bg=CARD_COLOR, fg=warna)
        nilai.pack(anchor="w", pady=(8, 0))
        return nilai

    def refresh_dashboard(self):
        self.val_books.config(text=str(len(self.jurnal.buku)))
        self.val_movies.config(text=str(len(self.jurnal.film)))
        self.val_reviews.config(text=str(self.jurnal.jumlah_review()))
        for widget in self.frame_progress.winfo_children():
            widget.destroy()
        jumlah = 0
        for b in self.jurnal.buku:
            if b.status == "Currently Reading" and jumlah < 3:
                baris = tk.Frame(self.frame_progress, bg=CARD_COLOR)
                baris.pack(fill="x", pady=3)
                tk.Label(baris, text="●", bg=CARD_COLOR, fg=ACCENT_COLOR).pack(side="left")
                tk.Label(baris, text=f"Reading: {b.judul}", font=("Segoe UI", 10), bg=CARD_COLOR,
                         fg=TEXT_COLOR, width=34, anchor="w").pack(side="left", padx=8)
                ttk.Progressbar(baris, maximum=100, value=b.persen(), length=200,
                                style="Cyan.Horizontal.TProgressbar").pack(side="left")
                tk.Label(baris, text=f"{b.persen()}%", bg=CARD_COLOR, fg=CYAN_COLOR,
                         font=("Segoe UI", 10, "bold")).pack(side="left", padx=8)
                jumlah += 1
        for f in self.jurnal.film:
            if f.status == "Watching" and jumlah < 3:
                baris = tk.Frame(self.frame_progress, bg=CARD_COLOR)
                baris.pack(fill="x", pady=3)
                tk.Label(baris, text="●", bg=CARD_COLOR, fg=CYAN_COLOR).pack(side="left")
                tk.Label(baris, text=f"Watching: {f.judul}", font=("Segoe UI", 10),
                         bg=CARD_COLOR, fg=TEXT_COLOR, anchor="w").pack(side="left", padx=8)
                jumlah += 1
        if jumlah == 0:
            tk.Label(self.frame_progress, text="Nothing in progress yet. Add a book or movie to get started.",
                     font=("Segoe UI", 10), bg=CARD_COLOR, fg=MUTED_COLOR).pack(anchor="w")

    # halaman buku
    def build_books(self):
        page = self.new_page("My Books", "My Books", "Track what you read and how far you've gone.")
        form = self.make_card(page)
        form.pack(fill="x", pady=(14, 8))
        self.b_judul = self.entry_field(form, "Title", 0, 18)
        self.b_penulis = self.entry_field(form, "Author", 1, 14)
        self.b_genre = self.combo_field(form, "Genre", 2, GENRE_BUKU, 12, bisa_ketik=True)
        self.b_total = self.entry_field(form, "Pages", 3, 7)
        self.b_status = self.combo_field(form, "Status", 4, STATUS_BUKU, 14)
        self.make_button(form, "Add book", self.tambah_buku).grid(row=1, column=5, sticky="w")

        daftar = self.make_card(page)
        daftar.pack(fill="both", expand=True)
        self.f_buku = self.filter_bar(daftar, STATUS_BUKU, self.refresh_books)
        kolom = ("Title", "Author", "Genre", "Pages", "Last page", "Progress", "Status")
        self.tabel_buku = self.make_table(daftar, kolom, (170, 110, 90, 55, 70, 70, 110), 6)
        self.tabel_buku.bind("<<TreeviewSelect>>", self.pilih_buku)

        aksi = self.make_card(page)
        aksi.pack(fill="x", pady=(8, 0))
        self.lbl_detail_buku = self.label(aksi, "Select a book to see your progress.", muted=False)
        self.lbl_detail_buku.pack(anchor="w")
        self.bar_buku = ttk.Progressbar(aksi, maximum=100, style="Cyan.Horizontal.TProgressbar")
        self.bar_buku.pack(fill="x", pady=6)
        baris = tk.Frame(aksi, bg=CARD_COLOR)
        baris.pack(fill="x")
        self.label(baris, "Last page:").pack(side="left")
        self.ent_halaman = self.make_entry(baris, 7)
        self.ent_halaman.pack(side="left", padx=6, ipady=3)
        self.make_button(baris, "Update page", self.perbarui_halaman).pack(side="left", padx=4)
        self.cmb_ubah_buku = ttk.Combobox(baris, values=STATUS_BUKU, state="readonly", width=16)
        self.cmb_ubah_buku.current(0)
        self.cmb_ubah_buku.pack(side="left", padx=(16, 4))
        self.make_button(baris, "Change status", self.ubah_status_buku,
                         warna="#0EA5C4", hover="#0B87A0").pack(side="left", padx=4)
        self.make_button(baris, "Delete", self.hapus_buku, warna=RED_COLOR,
                         hover=RED_DARK).pack(side="right")

    def tambah_buku(self):
        judul = self.b_judul.get().strip()
        penulis = self.b_penulis.get().strip()
        genre = self.b_genre.get().strip() or "Other"
        if judul == "" or penulis == "":
            messagebox.showerror("Incomplete data", "Title and author are required.")
            return
        try:
            total = validasi_angka(self.b_total.get(), "Pages", 1, 100000)
        except ValueError as e:
            messagebox.showerror("Invalid input", str(e))
            return
        status = self.b_status.get()
        terakhir = total if status == "Completed" else 0
        self.jurnal.buku.append(Buku(judul, penulis, genre, total, terakhir, status))
        for entry in (self.b_judul, self.b_penulis, self.b_total):
            entry.delete(0, "end")
        self.save_and_refresh()

    def pilih_buku(self, _event=None):
        pilihan = self.tabel_buku.selection()
        for buku in self.jurnal.buku:
            if pilihan and buku.id == pilihan[0]:
                self.lbl_detail_buku.config(text=buku.ringkasan())
                self.bar_buku["value"] = buku.persen()
                self.ent_halaman.delete(0, "end")
                self.ent_halaman.insert(0, str(buku.halaman_terakhir))
                self.cmb_ubah_buku.set(buku.status)

    def perbarui_halaman(self):
        buku = self.selected_item(self.tabel_buku, self.jurnal.buku)
        if buku is None:
            return
        try:
            halaman = validasi_angka(self.ent_halaman.get(), "Last page", 0, buku.total_halaman)
        except ValueError as e:
            messagebox.showerror("Invalid input", str(e))
            return
        buku.perbarui_halaman(halaman)
        self.save_and_refresh()

    def ubah_status_buku(self):
        buku = self.selected_item(self.tabel_buku, self.jurnal.buku)
        if buku is None:
            return
        buku.ubah_status(self.cmb_ubah_buku.get())
        self.save_and_refresh()

    def hapus_buku(self):
        buku = self.selected_item(self.tabel_buku, self.jurnal.buku)
        if buku is None:
            return
        if messagebox.askyesno("Delete book", f"Delete \"{buku.judul}\" from your list?"):
            self.jurnal.buku.remove(buku)
            self.save_and_refresh()

    def refresh_books(self):
        self.tabel_buku.delete(*self.tabel_buku.get_children())
        filter_status = self.f_buku.get()
        nomor = 0
        for b in self.jurnal.buku:
            if filter_status != "All" and b.status != filter_status:
                continue
            warna_baris = "even" if nomor % 2 == 0 else "odd"
            self.tabel_buku.insert("", "end", iid=b.id, tags=(TAG_STATUS[b.status], warna_baris),
                                   values=(b.judul, b.penulis, b.genre, b.total_halaman,
                                           b.halaman_terakhir, f"{b.persen()}%", b.status))
            nomor += 1

    # halaman film
    def build_movies(self):
        page = self.new_page("My Movies", "My Movies", "Build your watchlist and rate what you've seen.")
        form = self.make_card(page)
        form.pack(fill="x", pady=(14, 8))
        self.m_judul = self.entry_field(form, "Title", 0, 24)
        self.m_genre = self.combo_field(form, "Genre", 1, GENRE_FILM, 12, bisa_ketik=True)
        self.m_tahun = self.entry_field(form, "Release year", 2, 8)
        self.m_tahun.insert(0, str(date.today().year))
        self.m_status = self.combo_field(form, "Status", 3, STATUS_FILM, 14)
        self.make_button(form, "Add movie", self.tambah_film).grid(row=1, column=4, sticky="w")

        daftar = self.make_card(page)
        daftar.pack(fill="both", expand=True)
        self.f_film = self.filter_bar(daftar, STATUS_FILM, self.refresh_movies)
        kolom = ("Title", "Genre", "Year", "Rating", "Status")
        self.tabel_film = self.make_table(daftar, kolom, (240, 110, 60, 110, 120), 5)
        self.tabel_film.bind("<<TreeviewSelect>>", self.pilih_film)

        aksi = self.make_card(page)
        aksi.pack(fill="x", pady=(8, 0))
        self.lbl_detail_film = self.label(aksi, "Select a movie to rate and review it.", muted=False)
        self.lbl_detail_film.pack(anchor="w")
        atas = tk.Frame(aksi, bg=CARD_COLOR)
        atas.pack(fill="x", pady=(6, 4))
        self.label(atas, "Rating (0-5):").pack(side="left")
        self.var_rating = tk.StringVar(value="0")
        ttk.Spinbox(atas, from_=0, to=5, width=4, textvariable=self.var_rating).pack(side="left", padx=6)
        self.txt_ulasan = tk.Text(aksi, height=3, wrap="word", bg=FIELD_COLOR, fg=TEXT_COLOR,
                                  insertbackground=TEXT_COLOR, relief="flat", font=("Segoe UI", 10),
                                  highlightthickness=1, highlightbackground=LINE_COLOR,
                                  highlightcolor=ACCENT_COLOR)
        self.txt_ulasan.pack(fill="x")
        baris = tk.Frame(aksi, bg=CARD_COLOR)
        baris.pack(fill="x", pady=(6, 0))
        self.make_button(baris, "Save rating & review", self.simpan_penilaian).pack(side="left")
        self.cmb_ubah_film = ttk.Combobox(baris, values=STATUS_FILM, state="readonly", width=16)
        self.cmb_ubah_film.current(0)
        self.cmb_ubah_film.pack(side="left", padx=(16, 4))
        self.make_button(baris, "Change status", self.ubah_status_film,
                         warna="#0EA5C4", hover="#0B87A0").pack(side="left", padx=4)
        self.make_button(baris, "Delete", self.hapus_film, warna=RED_COLOR,
                         hover=RED_DARK).pack(side="right")

    def tambah_film(self):
        judul = self.m_judul.get().strip()
        genre = self.m_genre.get().strip() or "Other"
        if judul == "":
            messagebox.showerror("Incomplete data", "Movie title is required.")
            return
        try:
            tahun = validasi_angka(self.m_tahun.get(), "Release year", 1888, date.today().year + 5)
        except ValueError as e:
            messagebox.showerror("Invalid input", str(e))
            return
        film = Film(judul, genre, tahun)
        film.ubah_status(self.m_status.get())
        self.jurnal.film.append(film)
        self.m_judul.delete(0, "end")
        self.save_and_refresh()

    def pilih_film(self, _event=None):
        pilihan = self.tabel_film.selection()
        for film in self.jurnal.film:
            if pilihan and film.id == pilihan[0]:
                self.lbl_detail_film.config(text=film.ringkasan())
                self.var_rating.set(str(film.rating))
                self.txt_ulasan.delete("1.0", "end")
                self.txt_ulasan.insert("1.0", film.ulasan)
                self.cmb_ubah_film.set(film.status)

    def simpan_penilaian(self):
        film = self.selected_item(self.tabel_film, self.jurnal.film)
        if film is None:
            return
        try:
            rating = validasi_angka(self.var_rating.get(), "Rating", 0, 5)
        except ValueError as e:
            messagebox.showerror("Invalid input", str(e))
            return
        film.beri_penilaian(rating, self.txt_ulasan.get("1.0", "end").strip())
        if rating > 0 and film.status != "Watched":
            if messagebox.askyesno("Mark as watched?", "This movie isn't marked as Watched yet. Mark it now?"):
                film.ubah_status("Watched")
        self.save_and_refresh()

    def ubah_status_film(self):
        film = self.selected_item(self.tabel_film, self.jurnal.film)
        if film is None:
            return
        film.ubah_status(self.cmb_ubah_film.get())
        self.save_and_refresh()

    def hapus_film(self):
        film = self.selected_item(self.tabel_film, self.jurnal.film)
        if film is None:
            return
        if messagebox.askyesno("Delete movie", f"Delete \"{film.judul}\" from your list?"):
            self.jurnal.film.remove(film)
            self.save_and_refresh()

    def refresh_movies(self):
        self.tabel_film.delete(*self.tabel_film.get_children())
        filter_status = self.f_film.get()
        nomor = 0
        for f in self.jurnal.film:
            if filter_status != "All" and f.status != filter_status:
                continue
            warna_baris = "even" if nomor % 2 == 0 else "odd"
            self.tabel_film.insert("", "end", iid=f.id, tags=(TAG_STATUS[f.status], warna_baris),
                                   values=(f.judul, f.genre, f.tahun, f.bintang(), f.status))
            nomor += 1

    # ---------- halaman review (riwayat tontonan)
    def build_review(self):
        page = self.new_page("Review", "Review", "Your watch history and the reviews you've written.")
        kartu = self.make_card(page)
        kartu.pack(fill="both", expand=True, pady=(14, 0))
        kolom = ("Date", "Title", "Genre", "Year", "Rating", "Review")
        self.tabel_review = self.make_table(kartu, kolom, (90, 170, 90, 50, 100, 220), 12)
        self.tabel_review.bind("<<TreeviewSelect>>", self.pilih_review)
        self.lbl_review = tk.Label(kartu, text="Select a movie to read the full review.",
                                   font=("Segoe UI", 10), bg=CARD_COLOR, fg=TEXT_COLOR,
                                   wraplength=640, justify="left", anchor="w")
        self.lbl_review.pack(fill="x", pady=(10, 0))

    def pilih_review(self, _event=None):
        pilihan = self.tabel_review.selection()
        for film in self.jurnal.film:
            if pilihan and film.id == pilihan[0]:
                self.lbl_review.config(text=f"{film.ringkasan()}\n{film.ulasan or 'No review yet.'}")

    def refresh_review(self):
        self.tabel_review.delete(*self.tabel_review.get_children())
        ditonton = [f for f in self.jurnal.film if f.status == "Watched"]
        ditonton.sort(key=lambda f: f.tanggal_ditonton, reverse=True)
        nomor = 0
        for f in ditonton:
            ulasan = f.ulasan.replace("\n", " ")
            if len(ulasan) > 45:
                ulasan = ulasan[:42] + "..."
            warna_baris = "even" if nomor % 2 == 0 else "odd"
            self.tabel_review.insert("", "end", iid=f.id, tags=(warna_baris,),
                                     values=(f.tanggal_ditonton, f.judul, f.genre, f.tahun,
                                             f.bintang(), ulasan))
            nomor += 1

    def refresh_all(self):
        self.refresh_dashboard()
        self.refresh_books()
        self.refresh_movies()
        self.refresh_review()


# Menjalankan aplikasi
if __name__ == "__main__":
    root = tk.Tk()
    JournalApp(root)
    root.mainloop()
