# corsogenomica

### per spostare file dalla repository locale a quella online usiamo i comandi:

* _git add_ --> per aggiungere quei file tra quelli da spostare

* _git status_ --> controllare i file rossi e verdi (locali e non)

* _git commit_ -m  "contenuto del commit" --> per committare le modifiche e confermarle

* _git push_ --> spinge i file nella repository online

* _git log_ --> registro dei commit




### per l'accesso al server
--> `ssh STUDENTI^andrea.bellaveglia@137.204.142.242`

* _ls_ --> lista dei file

* _ll_ --> lista completa di dati riguardanti e caratteristiche dei file

* _cd_ --> change directory
* cd .. permette di uscire da una cartella
* _mkdir_ <nome_cartella>/ permette di creare una nuova cartella

* _conda activate_ --> cambiare environment

* per entrare nella _screen_ --> tmux a -t nome della screen (la mia si chiama general)
* per creare una nuova _screen_ --> tmux new -s

* ln -s permette di creare un link e per fare in modo che venga creato nella cartella desiderata bisogna mettere in fondo un punto.

* _mv_ <nome_file> <nuovo_nome> --> permette di cambiare nome di un file, mv può essere usato anche per spostare file da una directory all'altra

* _cat_ --> ci permette di stampare in standard output il contenuto di un file

* _rm_ --> permette di rimuovere i file, se accoppiato a -r (recurrent) permette di eliminare le directory

---

Per creare una nuova screen premere Ctrl+A e poi C, per muoversi poi tra le screen si può usare Ctrl+A e poi N (next) o P (previous).


# Genome Annotation 

L'annotazione è un processo ciclico diviso in diversi round durante i quali avvengono annotazioni cicliche del genoma. Il programma che usiamo per l'annotazione è Maker. 
Per iniziare è necessario modificare le opzioni (i control file) del programma per adattarlo alle nostre necessità. 

Con il comando maker -CTL creiamo i ctl file. Quello di nostro interesse è maker_opts.ctl. 

Three files are generated:

* maker_bopts: parameters for the software used by MAKER; we maintain default parameters. Here, a great source to understand each input parameter in MAKER.
* maker_exe: paths to all softwares
* maker_opts: MAKER run parameters; here we need to modify

Con nano possiamo modificare lo script inserendo il genoma da annotare, i proteomi di organismi vicni filogeneticamente a quello da noi in studio per creare un pool
di proteine con il quale il programma possa fare matchmaking rispetto al genoma che gli  abbiamo fornito e fornire una library che permetta di mascherare il materiale 
ripetuto. Dopodichè possiamo personalizzare il comportamento del programma dandogli indicazioni sui tipi di predizioni che deve fare (protein2genome nel nostro caso 
nel primo round), in numero di CPU che mettiamo a disposizione nonché fornito le informazioni riguardo le thrashold di ricerca delle proteine (minimo numero di amminoacidi 
per riconoscere una proteina come tale, permettere l'alternative splicing ecc..). 


Dal primo round di annotazione otteniamo un file di nome maker.tar.gz che decomprimiamo con tar -z -xf. 
Possiamo così lanciare i comandi: 

```
fasta_merge -d Anoste_rnd1_master_datastore_index.log
gff3_merge -d Anoste_rnd1_master_datastore_index.log
```

Dopodiché possiamo lanciare due comandi (enviroment GAAS) ce ci permettono di ottenere informazioni riguardo i dati che abbiamo ottenuto tramite l'annotazione:

```
agat_sp_statistics.pl --gff Anoste_rnd1.all.gff -o Anoste_rnd1_model_stats.log
agat_sq_repeats_analyzer.pl -i Anoste_rnd1.all.gff -o Anoste_rnd1_reapeats.log
```

__N.B.__(per il genome report --> con i risultati del secondo comando possiamo fare un pie chart per mostrare la distribuzione degli elementi ripetuti all'interno del genoma in analisi, mentre dal primo possiamo ricavare delle informazioni che possiamo anche comparare con altre annotazioni disponibili on line per capire la bontà della nostra analisi e anche le differenze esistenti) 

Con il pacchetto di tool SNAP è possibile creare modelli di predizione di porzioni codificanti del genoma, sotto forma di file utilizzabili poi da maker. Vengono estratti i modelli con i primi tre comandi, creato il modello unico e impacchettati poi con forge e assemblati in un file hammer.   

SNAP.sh :

```
maker2zff -c 0 -e 0 -l 80 -x 0.1 -d ../Anoste_rnd1_master_datastore_index.log #To extract gene models based on multiple filter criter>
fathom genome.ann genome.dna -gene-stats > Anoste_rnd1_fathom.stats #Print some summary statistics of the selected gene models
fathom genome.ann genome.dna -validate #Validate gene models and print summary statistics. Output is in stdout and cannot be redirect>
fathom genome.ann genome.dna -categorize 1000 #Extract gene models together with 1000 bp at both ends for training
fathom uni.ann uni.dna -export 1000 -plus #Export and convert unique genes to strand plus. Typically, only the unique genes are used >

mkdir forge
cd forge

forge ../export.ann ../export.dna #call the parameter estimation program, better in another directory

cd ..

hmm-assembler.pl Anoste_rnd1 forge > Anoste_rnd1.hmm
```

Una volta finito il primo round possiamo proseguire al secondo round nel quale potremo utilizzare i modelli di predizione inferiti durante il primo round. 

Maker è un pacchetto di programmi e dunque se volessimo indagare quali dei programmi del pacchetto sono stati usati per il primo round dell'annotazione possiamo stampare con _awk_ la seconda colonna del file Anoste_rnd1.all.gff per poi ordinare la colonna e indentificare le istanze uniche nella colonna. 

```
awk '{print $2}' Anoste_rnd1.all.gff | sort | uniq

.
3
blastx
maker
protein2genome
repeatmasker
```

Se invece vogliamo filtrare il file per avere solo le righe che hanno una particolare caratteristica possiamo fare così:

```
awk '$2 == "protein2genome" {print $0}' Anoste_rnd1.all.gff  #con la prima parte stampiamo solo le righe protein2genome mentre con print $0 stampiamo tutta la riga e non solo la colonna filtrata. 
```

Creiamo così due file: protein2genome.gff e repeatmasker.gff che potremo inserire al posto dei proteomi delle specie affini e della libreria delle porzioni ripetute che abbiamo usato nel primo round, spostando così l'analisi dalla ricerca delle omologie all'utilizzo dei modelli che abbiamo creato. 

```
maker -base Anoste_rnd2  #in questo modo lanciamo lo script per la seconda annotazione, per la terza annotazione semplicemente bisognerebbe sostituire i modelli inferiti nel primo round con quelli inferiti nel secondo. 
```

# Dataset creation 

Per la nostra analisi abbiamo innanzitutto creato un set di genomi di specie selezionate per poter rispondere alla nostra domanda biologica. 

```
for gff in *; do agat_sp_keep_longest_isoform.pl --gff "$gff" -o ${gff/.gff/_longest.gff}; done
```
Dopodichè possiamo dunque trasformare le nostre sequenze nucleotidiche in sequenze amminoacidiche:

```
for gff in *_longest.gff; do agat_sp_extract_sequences.pl -g "$gff" -f ../00_genome/${gff/_longest.gff/.fna} -t cds -p --cfs --output ../02_proteoms/${gff/_longest.gff/.faa}; done
```

option description:

- --gff/-g #gff file name
- --output/-o #output file name
- -f #fasta file name
- -t #type of sequence to extract. In this case cds (coding sequences)
- -p #enable translation from nucleotide to amino acid
- --cfs #clean_final_stop deletes all * symbols that indicate a STOP codon at the end of the translated sequence (which is expected)


I comandi che abbiamo usato sono chiamati _for loop_, i quali sono strutturati in tre parti, il _for_ indica su quali file applicherà sequenzialmente il comando il computer (gff è il nome della variabile che creiamo per indicare i file, mentre con l'asterisco dopo in indichiamo che vogliamo tutti i file all'interno della cartella. Nel comando successivo all'asterisco segue longest.gff per indicare che vogliamo trasformare in proteine solo le isoforme identificate come le più lunghe dal comando precedente), il _do_ dopo il quale inseriamo l'operazione che vogliamo eseguire sui file infine il _done_ per chiudere il ciclo. 

Dobbiamo dunque eliminare dalle sequenze estratte le proteine risultanti dalla trasformazione di pseudogeni in sequenze amminoacidiche:

```
#!/bin/bash/

# list each plausible pseudogene present.

mkdir raw_proteomes
mv *.faa raw_proteomes/

#make proteome one line
cd raw_proteomes
for proteome in *.faa; do
        awk '{if(NR==1) {print $0} else {if($0 ~ /^>/) {print "\n"$0} else {printf $0}}}' "$proteome" > ../${proteome/.faa}".faa"
done
cd ..

#Extract all pseudogene names
mkdir 00_pseudogene_name

for proteome in *.faa; do
        species=$(basename -s .faa "$proteome")
        grep -B1 '*' "$proteome" | grep ">" >> 00_pseudogene_name/"$species"_pseudogenes_name.txt
done

#removes sequences identified as pseudogenes

for pseudo_file in 00_pseudogene_name/*_pseudogenes_name.txt; do
        species=$(basename -s _pseudogenes_name.txt "$pseudo_file")
        while IFS=$'\t' read -r header; do
                sed -i "/${header}/{N;d;}" "$species".faa # N option loads the next line found after the pattern and put it into pattern space too; d delete the pattern space

        done < "$pseudo_file"
done

mv 00_pseudogene_name ../00_genome

```
Cambiamo con il comando `awk '/^>/ {printf ">Anoste|protein%d\n", ++count; next} {print}' Anoste.faa > Anoste_changed` gli headers del proteoma di Anoste, in modo tale che gli headers siano tutti nella forma Anoste | protein[n].

Facciamo la stessa cosa per gli altri proteomi interessati dalla nostra ricerca, uniformando anche i loro headers in nome.specie | nome.proteina `for prote in *.faa; do sed -i -E "s/(>.[^ ]+) gene\=gene-(.[^ ]+) (.+$)/>"${prote/.faa/}"\|\2/" "$prote"; done`

Con i proteomi puliti possiamo dunque procedere con la creazione degli ortogruppi con Orthofinder:

`orthofinder -f ../00_data/02_proteoms -t 10 -a 10 -o ./00_orthofinder`

Orthofinder will print a lot of useful outputs. Some of the most important (IMO) are: `Comparative_Genomics_Statistics/Statistics_Overall.tsv` and `Comparative_Genomics_Statistics/Statistics_PerSpecies.tsv`

Orthogroups can be found in:

* Orthogroup_Sequences
* Single_Copy_Orthologue_Sequences

Possiamo utilizzare uno dei vari risultati di Orthofinder (Resolved gene trees) per fare il "pruning" tramite il programma DISCO. Questo processo si basa sul fatto che ci aspettiamo che i singoli gruppi di ortlogia siano coesi tra loro e che tagliando quindi alla base di questi sottogruppi questi rimangano coerenti. 

```
while IFS=' ' read -r OG tree; do python3 /home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/99_scripts/disco.py -i <(echo "$tree") -o ../../../01_DISCO/${OG/:/}.nwk -d "|" -m 4 --remove_in_paralogs --keep-labels --verbose >> ../../../01_DISCO/disco.log; done < <(sed -E 's/[A-Z][a-z]{5}_//g; s/\)n[0-9]*+/\)/g' Resolved_Gene_Trees.txt)
```

Possiamo poi eliminare i file vuoti degli ortogruppi che non sono sopravvissuti al pruning tramite:

`find . -size 0 -delete`

Dobbiamo dunque creare un file per ogni sottogruppo inferito da DISCO:

```
ln -s /home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/99_scripts/split_disco_output.sh

bash ../split_disco_output.sh ../00_Orthofinder/Results_Dec15/Orthogroup_sequences/
```

Sarà stata creata una cartella in 05 Disco_OG (cambiamo nome in 02_Disco_OG `mv Disco_OG 02_Disco_OG`)

`ls ../../../00_Orthofinder/ResultsDec15/Single_Copy_Orthologs_Sequences/*.fa |shuf -n200 > OG_for_speciestree.txt`

`sed 's |../../../00_Orthofinder/ResultsDec15/Single_Copy_Orthologs_Sequences/||; s/.fa//' OG_for_speciestree.txt`

Trimming:
`for aln in *; do bmge -i "$aln" -t AA -m BLOSUM62 -e 0.5 -g 0.4 -of ../01_trimmed/${aln/_aligned.faa/_trimmed.faa}; done`

Bmge v.2

Dopodichè vari passaggi che mi sono perso perchè stavo aggiustando l'orthofinder, comunque abbiamo usato IQTree 

Otteniamo un file tsv che va modificato per adattarlo ai programmi successivi, rimuovendo l'ultima colonna "total" `cut -f 1,2,3,4,5,6,7 Orthogroups. GeneCount.tsv | sed -E 's/^/NONE\t/`

Le analisi successive sono finalizzate alla trasformazione del nostro albero in un _time tree_. A questo scopo abbiamo precedentemente creato un file di calibrazione inferendo su _timetree.org_ i tempi di divergenza delle nostre specie.

Per inferire il time tree utilizziamo CAFE, che utilizza il birth and death model. In più è possibile precisare durante l'analisi dei valori come _lambda_ che specifica il tasso evolutivo di una o più specie o _gamma_ che invece specifica il tasso evolutivo di una o più famiglie geniche.  

`cafe5 -i <OG GENE COUNT> -t <NEWICK TIME TREE> -o Error_model -e`



