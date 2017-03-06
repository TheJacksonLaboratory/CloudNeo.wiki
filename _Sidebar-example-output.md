### Example output from Rabix executor on CloudNeo CWL:

```
ubuntu@ip-172-31-20-25:~/cloudneo$ ../rabix-backend-local-1.0.0-rc3/rabix cloudneo.cwl  inputs2.json 
[2017-03-06 18:10:39.278] [INFO] Pulling docker image variant-effect-predictor:cloudneo
[2017-03-06 18:10:39.278] [INFO] Pulling docker image samtools:cloudneo
[2017-03-06 18:10:39.954] [INFO] Running command line: samtools fastq /home/ubuntu/cloudneo/sample.bam > sample.fastq
[2017-03-06 18:10:40.044] [INFO] Running command line: tar xfz /home/ubuntu/cloudneo/homo_sapiens_vep_83_GRCh37.tar.gz -C /opt/variant_effect_predictor_83/cache && perl /opt/variant_effect_predictor_83/ensembl-tools-release-83/scripts/variant_effect_predictor/variant_effect_predictor.pl --input_file /home/ubuntu/cloudneo/JWCI-8-C_SRR479577_T.sort.mutect.vcf --dir /opt/variant_effect_predictor_83/cache --offline --output_file JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf --stats_file JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf_summary.html --filter_common --html --vcf
[2017-03-06 18:10:40.316] [INFO] Job root.samtools_fastq has started
[2017-03-06 18:10:40.484] [INFO] Job root.Variant_Effect_Predictor has started
[2017-03-06 18:12:10.643] [INFO] Job root.samtools_fastq has completed
[2017-03-06 18:12:10.787] [INFO] Pulling docker image bwa:cloudneo
[2017-03-06 18:12:10.812] [INFO] Running command line: bwa aln -e 0 -o 0 /home/ubuntu/cloudneo/HLA-I_II_CDS.fasta /home/ubuntu/cloudneo/c-2017030618103856/root/samtools_fastq/sample.fastq > sample.aln.sai
[2017-03-06 18:12:11.029] [INFO] Job root.bwa_aln has started
[2017-03-06 18:15:58.850] [INFO] Job root.bwa_aln has completed
[2017-03-06 18:15:58.986] [INFO] Pulling docker image bwa:cloudneo
[2017-03-06 18:15:59.011] [INFO] Running command line: bwa samse /home/ubuntu/cloudneo/HLA-I_II_CDS.fasta /home/ubuntu/cloudneo/c-2017030618103856/root/bwa_aln/sample.aln.sai /home/ubuntu/cloudneo/c-2017030618103856/root/samtools_fastq/sample.fastq > sample.sam
[2017-03-06 18:15:59.250] [INFO] Job root.bwa_sampe has started
[2017-03-06 18:18:01.869] [INFO] Job root.bwa_sampe has completed
[2017-03-06 18:18:01.884] [INFO] Pulling docker image hlaminer:cloudneo
[2017-03-06 18:18:01.905] [INFO] Running command line: /usr/local/bin/HLAminer_v1.3/bin/HLAminer.pl -a /home/ubuntu/cloudneo/c-2017030618103856/root/bwa_sampe/sample.sam -s 500 -h /home/ubuntu/cloudneo/HLA-I_II_CDS.fasta -e 1
[2017-03-06 18:18:02.160] [INFO] Job root.hlaminer has started
[2017-03-06 18:19:52.520] [INFO] Job root.hlaminer has completed
[2017-03-06 18:21:03.655] [INFO] Job root.Variant_Effect_Predictor has completed
[2017-03-06 18:21:03.785] [INFO] Pulling docker image python:2.7
[2017-03-06 18:21:03.808] [INFO] Running command line: python add_header.py /home/ubuntu/cloudneo/c-2017030618103856/root/Variant_Effect_Predictor/JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf > JWCI-8-C_SRR479577_T.sort.mutect.vep.nochr.vcf
[2017-03-06 18:21:04.041] [INFO] Job root.vcf_parser has started
[2017-03-06 18:21:05.464] [INFO] Job root.vcf_parser has completed
[2017-03-06 18:21:05.587] [INFO] Pulling docker image protein-translator:cloudneo
[2017-03-06 18:21:05.618] [INFO] Running command line: Rscript protein_translator.r /home/ubuntu/cloudneo/Homo_sapiens.GRCh37.75.gtf /home/ubuntu/cloudneo/HumanProteins.GRCh37.75.csv /home/ubuntu/cloudneo/c-2017030618103856/root/vcf_parser/JWCI-8-C_SRR479577_T.sort.mutect.vep.nochr.vcf JWCI-8-C_SRR479577_T.sort.mutect.vep.exome.xls JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.fasta JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.fasta 10
[2017-03-06 18:21:05.837] [INFO] Job root.Protein_Translator has started
[2017-03-06 18:21:47.345] [INFO] Job root.Protein_Translator has completed
[2017-03-06 18:21:47.485] [INFO] Pulling docker image netmhcpan:cloudneo
[2017-03-06 18:21:47.487] [INFO] Pulling docker image netmhcpan:cloudneo
[2017-03-06 18:21:47.509] [INFO] Running command line: python netmhcpan_parser.py -f /home/ubuntu/cloudneo/c-2017030618103856/root/Protein_Translator/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.fasta -hla /home/ubuntu/cloudneo/c-2017030618103856/root/hlaminer/HLAminer_HPRA.csv -d /home/ubuntu/cloudneo/netmhcpan-3.0.imgt.fasta -l 9 && mv outputs/* .
[2017-03-06 18:21:47.528] [INFO] Running command line: python netmhcpan_parser.py -f /home/ubuntu/cloudneo/c-2017030618103856/root/Protein_Translator/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.fasta -hla /home/ubuntu/cloudneo/c-2017030618103856/root/hlaminer/HLAminer_HPRA.csv -d /home/ubuntu/cloudneo/netmhcpan-3.0.imgt.fasta -l 9 && mv outputs/* .
[2017-03-06 18:21:47.812] [INFO] Job root.netmhcpan_1 has started
[2017-03-06 18:21:48.022] [INFO] Job root.netmhcpan has started
[2017-03-06 18:28:49.904] [INFO] Job root.netmhcpan_1 has completed
[2017-03-06 18:28:50.351] [INFO] Job root.netmhcpan has completed
{
  "control_fasta_1" : {
    "checksum" : "sha1$b57bde2e853cf6ea704fb80767ee726212111934",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Protein_Translator/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.fasta",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.fasta",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Protein_Translator/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.fasta",
    "secondaryFiles" : [ ],
    "size" : 3330
  },
  "html_output" : {
    "checksum" : "sha1$62594eacfa72fb6064ec164e4d72dccd89b53c98",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Variant_Effect_Predictor/JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf.html",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf.html",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Variant_Effect_Predictor/JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf.html",
    "secondaryFiles" : [ ],
    "size" : 16466
  },
  "html_summary" : {
    "checksum" : "sha1$6df0997303c16eaa3fb4586abd4e5772c6bef824",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Variant_Effect_Predictor/JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf_summary.html",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf_summary.html",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Variant_Effect_Predictor/JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf_summary.html",
    "secondaryFiles" : [ ],
    "size" : 16708
  },
  "netmhcpan_outputs_txt" : [ {
    "checksum" : "sha1$738e7bda0ddbbfb2dae9c76c313d1e565972d8ca",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-C06-103.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-C06-103.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-C06-103.txt",
    "secondaryFiles" : [ ],
    "size" : 224856
  }, {
    "checksum" : "sha1$f004bf6174898c9fa6d31f94b1a71046044be8ad",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A23-01.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A23-01.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A23-01.txt",
    "secondaryFiles" : [ ],
    "size" : 249995
  }, {
    "checksum" : "sha1$d52a71cb5e88a9c978a46f018e410bb57cc461e5",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A24-02.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A24-02.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A24-02.txt",
    "secondaryFiles" : [ ],
    "size" : 250049
  }, {
    "checksum" : "sha1$8048b9b8a65cb96e72423dae90b4fe034d5e041a",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B40-06.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B40-06.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B40-06.txt",
    "secondaryFiles" : [ ],
    "size" : 250007
  }, {
    "checksum" : "sha1$4231d5db83f8b090c26d070a6fcb6a46fa2b35f9",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B53-01.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B53-01.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B53-01.txt",
    "secondaryFiles" : [ ],
    "size" : 250121
  } ],
  "netmhcpan_outputs_txt_2" : [ {
    "checksum" : "sha1$a8375bb11de5400dab239f8110cd6579ac771951",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A23-01.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A23-01.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A23-01.txt",
    "secondaryFiles" : [ ],
    "size" : 249979
  }, {
    "checksum" : "sha1$e6dfe466bbf9a97fe83ce61ba1d6027d6a3f1289",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B53-01.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B53-01.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B53-01.txt",
    "secondaryFiles" : [ ],
    "size" : 250069
  }, {
    "checksum" : "sha1$aef5322600178352496c19274f44b801e4db30af",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-C06-103.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-C06-103.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-C06-103.txt",
    "secondaryFiles" : [ ],
    "size" : 224864
  }, {
    "checksum" : "sha1$b89d614907883c00cdfdeded5d35b2f9aec49a45",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B40-06.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B40-06.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B40-06.txt",
    "secondaryFiles" : [ ],
    "size" : 249973
  }, {
    "checksum" : "sha1$60f52646f2776f74d9fe0264006d9dd6aac6eea6",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A24-02.txt",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A24-02.txt",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A24-02.txt",
    "secondaryFiles" : [ ],
    "size" : 250015
  } ],
  "netmhcpan_outputs_xls" : [ {
    "checksum" : "sha1$e61897b9707be38e3edd1e46514a0eacf2a1567f",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-C06-103.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-C06-103.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-C06-103.xls",
    "secondaryFiles" : [ ],
    "size" : 102602
  }, {
    "checksum" : "sha1$ee962f6ad3be2035b6b3b97827446e8d69a56b49",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A23-01.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A23-01.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A23-01.xls",
    "secondaryFiles" : [ ],
    "size" : 100971
  }, {
    "checksum" : "sha1$243328f863522afd51e837b8bead949b88544aca",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A24-02.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A24-02.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-A24-02.xls",
    "secondaryFiles" : [ ],
    "size" : 101002
  }, {
    "checksum" : "sha1$61e1cea00a1945f0d70fa8feac1581308f9f6e4b",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B40-06.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B40-06.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B40-06.xls",
    "secondaryFiles" : [ ],
    "size" : 101140
  }, {
    "checksum" : "sha1$17f0fb4a396d8c34c5b5bb8274da6464d118b6f6",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B53-01.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B53-01.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.HLA-B53-01.xls",
    "secondaryFiles" : [ ],
    "size" : 100963
  } ],
  "netmhcpan_outputs_xls_2" : [ {
    "checksum" : "sha1$519ea01a71c912c99f6bf14816fe4f746edaabf2",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B53-01.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B53-01.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B53-01.xls",
    "secondaryFiles" : [ ],
    "size" : 100985
  }, {
    "checksum" : "sha1$44c65bba242ecea3b9691cedfe7e1c782fbba4aa",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A23-01.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A23-01.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A23-01.xls",
    "secondaryFiles" : [ ],
    "size" : 101022
  }, {
    "checksum" : "sha1$2db470956d8a8961260f546cecd2d13a5c33cdf7",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-C06-103.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-C06-103.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-C06-103.xls",
    "secondaryFiles" : [ ],
    "size" : 102633
  }, {
    "checksum" : "sha1$8685a04dcde27e554b9d401d8b9eaae67dae28b8",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B40-06.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B40-06.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-B40-06.xls",
    "secondaryFiles" : [ ],
    "size" : 101158
  }, {
    "checksum" : "sha1$0904c1128fa344befef05d8aeed48ca9ee64df94",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A24-02.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A24-02.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/netmhcpan_1/JWCI-8-C_SRR479577_T.sort.mutect.vep.normal.HLA-A24-02.xls",
    "secondaryFiles" : [ ],
    "size" : 101067
  } ],
  "output_vcf_file" : {
    "checksum" : "sha1$ed036e48c65af4075a044e39cab1a7aebd3d9e3c",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/vcf_parser/JWCI-8-C_SRR479577_T.sort.mutect.vep.nochr.vcf",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.nochr.vcf",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/vcf_parser/JWCI-8-C_SRR479577_T.sort.mutect.vep.nochr.vcf",
    "secondaryFiles" : [ ],
    "size" : 115214
  },
  "output_xls" : {
    "checksum" : "sha1$026de8872196090857b01ae29a5139f19588a4cf",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Protein_Translator/JWCI-8-C_SRR479577_T.sort.mutect.vep.exome.xls",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.exome.xls",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Protein_Translator/JWCI-8-C_SRR479577_T.sort.mutect.vep.exome.xls",
    "secondaryFiles" : [ ],
    "size" : 132611
  },
  "predictions_file" : {
    "checksum" : "sha1$6b946eb16aeca8193a49a99326ddc908df4113fe",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/hlaminer/HLAminer_HPRA.csv",
    "name" : "HLAminer_HPRA.csv",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/hlaminer/HLAminer_HPRA.csv",
    "secondaryFiles" : [ ],
    "size" : 2971
  },
  "tumor_fasta_1" : {
    "checksum" : "sha1$ee8f5c634c3c0f4e16a54b18e45c21e2607aa891",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Protein_Translator/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.fasta",
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.fasta",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Protein_Translator/JWCI-8-C_SRR479577_T.sort.mutect.vep.tumor.fasta",
    "secondaryFiles" : [ ],
    "size" : 3330
  },
  "vep_output" : {
    "checksum" : "sha1$122c9a8243ec362ac4f40c2ec6225f6b29885edb",
    "class" : "File",
    "location" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Variant_Effect_Predictor/JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf",
    "metadata" : { },
    "name" : "JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf",
    "path" : "/home/ubuntu/cloudneo/c-2017030618103856/root/Variant_Effect_Predictor/JWCI-8-C_SRR479577_T.sort.mutect.vep.vcf",
    "secondaryFiles" : [ ],
    "size" : 5766859
  }
}
```