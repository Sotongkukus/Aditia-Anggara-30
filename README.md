# Aditia-Anggara-30
UTS Alpro
import java.util.Scanner;
import java.util.Locale;
import java.text.NumberFormat;

public class KalkulatorDayaListrikPremium {

    static Scanner input = new Scanner(System.in);

    static NumberFormat rupiah =
        NumberFormat.getCurrencyInstance(Locale.forLanguageTag("id-ID"));

    static final String RESET = "\u001B[0m";
    static final String CYAN = "\u001B[36m";
    static final String GREEN = "\u001B[32m";
    static final String YELLOW = "\u001B[33m";
    static final String RED = "\u001B[31m";
    static final String BLUE = "\u001B[34m";

    static final double BATAS_MAKSIMUM = 1000000000;

    public static void main(String[] args) {

        input.useLocale(Locale.US);
        int pilihan = 0;

        do {
            tampilkanHeader();
            tampilkanMenu();

            System.out.print(CYAN + "Pilih menu [1-6] : " + RESET);

            if (input.hasNextInt()) {
                pilihan = input.nextInt();

                switch (pilihan) {
                    case 1:
                        hitungDaya();
                        break;
                    case 2:
                        hitungEnergi();
                        break;
                    case 3:
                        hitungBiaya();
                        break;
                    case 4:
                        hitungArus();
                        break;
                    case 5:
                        informasi();
                        break;
                    case 6:
                        System.out.println(GREEN);
                        System.out.println("======================================");
                        System.out.println(" TERIMA KASIH TELAH MENGGUNAKAN");
                        System.out.println("    KALKULATOR DAYA LISTRIK");
                        System.out.println("======================================");
                        System.out.println(RESET);
                        break;
                    default:
                        System.out.println(RED +
                            "ERROR: Pilihan menu tidak tersedia!" + RESET);
                }
            } else {
                System.out.println(RED +
                    "ERROR: Pilihan harus berupa angka!" + RESET);
                input.next();
                pilihan = 0;
            }

            if (pilihan != 6) {
                jeda();
            }

        } while (pilihan != 6);

        input.close();
    }

    static void tampilkanHeader() {
        System.out.println(CYAN);
        System.out.println("==========================================");
        System.out.println("        KALKULATOR DAYA LISTRIK");
        System.out.println("           ELECTRIC CALCULATOR");
        System.out.println("==========================================");
        System.out.println(RESET);
    }

    static void tampilkanMenu() {
        System.out.println(BLUE);
        System.out.println("+----------------------------------------+");
        System.out.println("|               MENU UTAMA               |");
        System.out.println("+----------------------------------------+");
        System.out.println("|  1. Menghitung Daya Listrik            |");
        System.out.println("|  2. Menghitung Energi Listrik          |");
        System.out.println("|  3. Menghitung Biaya Listrik           |");
        System.out.println("|  4. Menghitung Arus Listrik            |");
        System.out.println("|  5. Informasi Program                  |");
        System.out.println("|  6. Keluar                             |");
        System.out.println("+----------------------------------------+");
        System.out.println(RESET);
    }

    // VALIDASI INPUT ANGKA
    static double inputAngka(String pesan) {
        double nilai;

        while (true) {
            System.out.print(YELLOW + pesan + RESET);

            if (input.hasNextDouble()) {
                nilai = input.nextDouble();

                if (!Double.isFinite(nilai)) {
                    System.out.println(RED +
                        "ERROR: Angka tidak valid!" + RESET);
                } else if (nilai < 0) {
                    System.out.println(RED +
                        "ERROR: Nilai tidak boleh negatif!" + RESET);
                } else if (nilai > BATAS_MAKSIMUM) {
                    System.out.println(RED +
                        "ERROR: Nilai melebihi batas maksimum!" + RESET);
                } else {
                    return nilai;
                }
            } else {
                System.out.println(RED +
                    "ERROR: Input harus berupa angka!" + RESET);
                input.next();
            }
        }
    }

    // VALIDASI PEMBAGI
    static double inputPembagi(String pesan) {
        double nilai;

        while (true) {
            nilai = inputAngka(pesan);

            if (nilai == 0) {
                System.out.println(RED +
                    "ERROR: Pembagi tidak boleh nol!" + RESET);
            } else {
                return nilai;
            }
        }
    }

    // VALIDASI JUMLAH PERANGKAT
    static int inputJumlahData(String pesan) {
        int jumlah;

        while (true) {
            System.out.print(YELLOW + pesan + RESET);

            if (input.hasNextInt()) {
                jumlah = input.nextInt();

                if (jumlah < 1 || jumlah > 10) {
                    System.out.println(RED +
                        "ERROR: Jumlah harus antara 1 sampai 10!" + RESET);
                } else {
                    return jumlah;
                }
            } else {
                System.out.println(RED +
                    "ERROR: Jumlah harus berupa bilangan bulat!" + RESET);
                input.next();
            }
        }
    }

    // MENGHITUNG DAYA
    static void hitungDaya() {
        System.out.println(CYAN + "\n===== PERHITUNGAN DAYA LISTRIK =====" + RESET);

        double tegangan = inputAngka("Masukkan tegangan (Volt) : ");
        double arus = inputAngka("Masukkan arus (Ampere)  : ");

        double daya = tegangan * arus;

        System.out.println(GREEN);
        System.out.println("========== HASIL PERHITUNGAN ==========");
        System.out.printf("Rumus       : P = V x I%n");
        System.out.printf("Perhitungan : %.2f x %.2f%n", tegangan, arus);
        System.out.printf("Daya        : %.2f Watt%n", daya);
        System.out.printf("Daya        : %.4f kW%n", daya / 1000);
        System.out.println("=======================================");
        System.out.println(RESET);
    }

    // MENGHITUNG ENERGI
    static void hitungEnergi() {
        System.out.println(CYAN + "\n===== PERHITUNGAN ENERGI LISTRIK =====" + RESET);

        double daya = inputAngka("Masukkan daya (Watt)   : ");
        double waktu = inputAngka("Waktu pemakaian (Jam) : ");

        double energi = (daya / 1000) * waktu;

        System.out.println(GREEN);
        System.out.println("========== HASIL PERHITUNGAN ==========");
        System.out.println("Rumus : E = P x t");
        System.out.printf("Energi listrik : %.4f kWh%n", energi);

        if (energi < 1) {
            System.out.println("Kategori : Rendah");
        } else if (energi <= 5) {
            System.out.println("Kategori : Sedang");
        } else {
            System.out.println("Kategori : Tinggi");
        }

        System.out.println("=======================================");
        System.out.println(RESET);
    }

    // MENGHITUNG BIAYA
    static void hitungBiaya() {
        System.out.println(CYAN + "\n===== PERHITUNGAN BIAYA LISTRIK =====" + RESET);

        int jumlah = inputJumlahData("Jumlah perangkat (1-10) : ");
        double daya = inputAngka("Masukkan daya (Watt)    : ");
        double waktu = inputAngka("Waktu pemakaian (Jam)  : ");
        double tarif = inputAngka("Tarif listrik (Rp/kWh) : ");

        double energi = (daya / 1000) * waktu * jumlah;
        double biaya = energi * tarif;

        System.out.println(GREEN);
        System.out.println("========== HASIL PERHITUNGAN ==========");
        System.out.println("Jumlah perangkat : " + jumlah);
        System.out.printf("Energi listrik   : %.4f kWh%n", energi);
        System.out.println("Tarif listrik    : " + rupiah.format(tarif));
        System.out.println("Total biaya      : " + rupiah.format(biaya));
        System.out.println("=======================================");
        System.out.println(RESET);
    }

    // MENGHITUNG ARUS
    static void hitungArus() {
        System.out.println(CYAN + "\n===== PERHITUNGAN ARUS LISTRIK =====" + RESET);

        double daya = inputAngka("Masukkan daya (Watt)     : ");
        double tegangan = inputPembagi("Masukkan tegangan (Volt): ");

        double arus = daya / tegangan;

        System.out.println(GREEN);
        System.out.println("========== HASIL PERHITUNGAN ==========");
        System.out.println("Rumus : I = P / V");
        System.out.printf("Arus listrik : %.4f Ampere%n", arus);
        System.out.println("=======================================");
        System.out.println(RESET);
    }

    // INFORMASI PROGRAM
    static void informasi() {
        System.out.println(CYAN);
        System.out.println("========== INFORMASI PROGRAM ==========");
        System.out.println(RESET);

        System.out.println("Nama Program : Kalkulator Daya Listrik");
        System.out.println("Versi        : Premium");
        System.out.println("Bahasa       : Java");
        System.out.println("Dibuat oleh  : Ir. Aditia Anggara, ST., MT., IPM., ASEAN Eng.");
        System.out.println("Dirilis pada : 18 November 2026");


        System.out.println("----------------------------------------");
        System.out.println("FITUR PROGRAM:");
        System.out.println("1. Menghitung daya listrik");
        System.out.println("2. Menghitung energi listrik");
        System.out.println("3. Menghitung biaya listrik");
        System.out.println("4. Menghitung arus listrik");
        System.out.println("5. Validasi input pengguna");

        System.out.println("----------------------------------------");
        System.out.println("RUMUS:");
        System.out.println("P = V x I");
        System.out.println("E = P x t");
        System.out.println("Biaya = Energi x Tarif");
        System.out.println("I = P / V");
        System.out.println("----------------------------------------");
    }

    // JEDA MENU
    static void jeda() {
        System.out.println(YELLOW +
            "\nTekan ENTER untuk kembali ke menu..." + RESET);

        input.nextLine();
        input.nextLine();
    }
}
