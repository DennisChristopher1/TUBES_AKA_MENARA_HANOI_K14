package main

const NMAX int = 25
const JUMLAH_TIANG int = 3

type tabPiringan [NMAX]int

type Tiang struct {
	isi    tabPiringan
	jumlah int
}

type tabTiang [JUMLAH_TIANG]Tiang

// Semua piringan diletakkan di tiang A, tiang B dan C dikosongkan.
func resetTiang(T *tabTiang, n int) {
	var i, j int

	for i = 0; i < JUMLAH_TIANG; i++ {
		T[i].jumlah = 0
		for j = 0; j < NMAX; j++ {
			T[i].isi[j] = 0
		}
	}

	for i = 0; i < n; i++ {
		T[0].isi[i] = n - i
	}
	T[0].jumlah = n
}

// Memindahkan piringan paling atas dari satu tiang ke tiang lain.
func pindah(T *tabTiang, dari, ke int) {
	var piringan int

	piringan = T[dari].isi[T[dari].jumlah-1]
	T[dari].isi[T[dari].jumlah-1] = 0
	T[dari].jumlah = T[dari].jumlah - 1

	T[ke].isi[T[ke].jumlah] = piringan
	T[ke].jumlah = T[ke].jumlah + 1
}
