# Kalkulator Diskon - by sherly amria salsa

def format_rupiah(angka):
    return f"Rp {angka:,.0f}".replace(",", ".")

nama_pembuat = "sherly amria salsa"

print("=" * 30)
print("   KALKULATOR DISKON")
print(f"   Dibuat oleh: {nama_pembuat}")
print("=" * 30)

while True:
    try:
        nama_barang = input("\nMasukkan nama barang: ")
        harga_awal = float(input("Masukkan harga awal (Rp): "))
        diskon = float(input("Masukkan diskon (%): "))

        potongan = harga_awal * diskon / 100
        harga_akhir = harga_awal - potongan

        print("\n--- HASIL ---")
        print(f"Nama Barang  : {nama_barang}")
        print(f"Harga Awal   : {format_rupiah(harga_awal)}")
        print(f"Diskon {diskon}%  : {format_rupiah(potongan)}")
        print(f"Harga Akhir  : {format_rupiah(harga_akhir)}")
        print("----------------------")
        print(f"Dibuat oleh: {nama_pembuat}")

        lagi = input("\nHitung lagi? (y/n): ").lower()
        if lagi != 'y':
            print(f"\nTerima kasih! Program by {nama_pembuat}")
            break

    except ValueError:
        print("Salah! Harga dan diskon harus angka ya.")
