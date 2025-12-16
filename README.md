# tugas_pbo_24074
class Hewan:
    def __init__(self, nama, habitat):
        self.nama = nama
        self.habitat = habitat

    def info(self):
        return f"Nama: {self.nama}, Habitat: {self.habitat}"


class Mamalia(Hewan):
    def __init__(self, nama, habitat, jumlah_kaki):
        super().__init__(nama, habitat)
        self.jumlah_kaki = jumlah_kaki

    def info(self):
        return f"[Mamalia] {super().info()}, Kaki: {self.jumlah_kaki}"


class Burung(Hewan):
    def __init__(self, nama, habitat, bisa_terbang):
        super().__init__(nama, habitat)
        self.bisa_terbang = bisa_terbang

    def info(self):
        return f"[Burung] {super().info()}, Bisa Terbang: {self.bisa_terbang}"

