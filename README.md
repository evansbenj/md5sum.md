# Get commandline using jobid
```
sacct -j <jobid> -o submitline -P
```

# Get directory from which a job is submitted
```
scontrol show job <jobid>
```
# rename a job
```
scontrol update job=123456 JobName=my_new_name
```

# Get lines with values higher than some number in two columns
```
awk '$5 > 10 && $6 > 10' file.txt
```

# Reheader for freebayes
```
samtools view -H fem_pygm_ELI1682_sorted_rg.bam > temp.sam
sed -i 's/ID:4/ID:fem_pygm_ELI1682/g' temp.sam
samtools reheader temp.sam fem_pygm_ELI1682_sorted_rg.bam > fem_pygm_ELI1682_sorted_rg_.bam
```
# Freebayes
```
/home/ben/projects/rrg-ben/ben/2025_allo_PacBio_assembly/ben_scripts/2025_freebayes.sh
```

# split up regions file for freebayes
You can see the max array size like this:
```
scontrol show config | grep MaxArraySize
```
On nibi, the MaxArraySize is 10000, so we need the regions file to be less than this.

Make a regions file like this:
```
module load samtools
samtools faidx reference
module load freebayes/1.3.7
fasta_generate_regions.py reference.fai 1000000 > regions.txt
```


```
lines=$(wc -l < regions.txt)
split -d -l $(( (lines + 109) / 110 )) regions.txt part_
```
Use sed to convert the 'part_' files above to bed files
```
for file in part_[0-9]*; do
    [ -f "$file" ] || continue
    awk -F '[:-]' 'BEGIN{OFS="\t"} {print $1,$2,$3}' "$file" > "${file}.tmp" && mv "${file}.tmp" "$file"
done
```

Then I think we need to make the end coordinate one less in place for all files like this:
```
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_00 > tmp && mv tmp part_00
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_01 > tmp && mv tmp part_01
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_02 > tmp && mv tmp part_02
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_03 > tmp && mv tmp part_03
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_04 > tmp && mv tmp part_04
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_05 > tmp && mv tmp part_05
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_06 > tmp && mv tmp part_06
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_07 > tmp && mv tmp part_07
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_08 > tmp && mv tmp part_08
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_09 > tmp && mv tmp part_09
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_10 > tmp && mv tmp part_10
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_11 > tmp && mv tmp part_11
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_12 > tmp && mv tmp part_12
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_13 > tmp && mv tmp part_13
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_14 > tmp && mv tmp part_14
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_15 > tmp && mv tmp part_15
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_16 > tmp && mv tmp part_16
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_17 > tmp && mv tmp part_17
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_18 > tmp && mv tmp part_18
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_19 > tmp && mv tmp part_19
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_20 > tmp && mv tmp part_20
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_21 > tmp && mv tmp part_21
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_22 > tmp && mv tmp part_22
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_23 > tmp && mv tmp part_23
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_24 > tmp && mv tmp part_24
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_25 > tmp && mv tmp part_25
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_26 > tmp && mv tmp part_26
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_27 > tmp && mv tmp part_27
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_28 > tmp && mv tmp part_28
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_29 > tmp && mv tmp part_29
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_30 > tmp && mv tmp part_30
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_31 > tmp && mv tmp part_31
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_32 > tmp && mv tmp part_32
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_33 > tmp && mv tmp part_33
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_34 > tmp && mv tmp part_34
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_35 > tmp && mv tmp part_35
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_36 > tmp && mv tmp part_36
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_37 > tmp && mv tmp part_37
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_38 > tmp && mv tmp part_38
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_39 > tmp && mv tmp part_39
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_40 > tmp && mv tmp part_40
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_41 > tmp && mv tmp part_41
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_42 > tmp && mv tmp part_42
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_43 > tmp && mv tmp part_43
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_44 > tmp && mv tmp part_44
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_45 > tmp && mv tmp part_45
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_46 > tmp && mv tmp part_46
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_47 > tmp && mv tmp part_47
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_48 > tmp && mv tmp part_48
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_49 > tmp && mv tmp part_49
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_50 > tmp && mv tmp part_50
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_51 > tmp && mv tmp part_51
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_52 > tmp && mv tmp part_52
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_53 > tmp && mv tmp part_53
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_54 > tmp && mv tmp part_54
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_55 > tmp && mv tmp part_55
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_56 > tmp && mv tmp part_56
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_57 > tmp && mv tmp part_57
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_58 > tmp && mv tmp part_58
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_59 > tmp && mv tmp part_59
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_60 > tmp && mv tmp part_60
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_61 > tmp && mv tmp part_61
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_62 > tmp && mv tmp part_62
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_63 > tmp && mv tmp part_63
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_64 > tmp && mv tmp part_64
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_65 > tmp && mv tmp part_65
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_66 > tmp && mv tmp part_66
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_67 > tmp && mv tmp part_67
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_68 > tmp && mv tmp part_68
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_69 > tmp && mv tmp part_69
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_70 > tmp && mv tmp part_70
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_71 > tmp && mv tmp part_71
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_72 > tmp && mv tmp part_72
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_73 > tmp && mv tmp part_73
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_74 > tmp && mv tmp part_74
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_75 > tmp && mv tmp part_75
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_76 > tmp && mv tmp part_76
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_77 > tmp && mv tmp part_77
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_78 > tmp && mv tmp part_78
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_79 > tmp && mv tmp part_79
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_80 > tmp && mv tmp part_80
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_81 > tmp && mv tmp part_81
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_82 > tmp && mv tmp part_82
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_83 > tmp && mv tmp part_83
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_84 > tmp && mv tmp part_84
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_85 > tmp && mv tmp part_85
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_86 > tmp && mv tmp part_86
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_87 > tmp && mv tmp part_87
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_88 > tmp && mv tmp part_88
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_89 > tmp && mv tmp part_89
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9000 > tmp && mv tmp part_9000
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9001 > tmp && mv tmp part_9001
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9002 > tmp && mv tmp part_9002
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9003 > tmp && mv tmp part_9003
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9004 > tmp && mv tmp part_9004
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9005 > tmp && mv tmp part_9005
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9006 > tmp && mv tmp part_9006
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9007 > tmp && mv tmp part_9007
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9008 > tmp && mv tmp part_9008
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9009 > tmp && mv tmp part_9009
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9010 > tmp && mv tmp part_9010
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9011 > tmp && mv tmp part_9011
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9012 > tmp && mv tmp part_9012
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9013 > tmp && mv tmp part_9013
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9014 > tmp && mv tmp part_9014
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9015 > tmp && mv tmp part_9015
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9016 > tmp && mv tmp part_9016
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9017 > tmp && mv tmp part_9017
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9018 > tmp && mv tmp part_9018
awk 'BEGIN{OFS="\t"} {$3=$3-1; print}' part_9019 > tmp && mv tmp part_9019
```


# freebayes bed file
Need to use unzipped ref for freebayes...

```
#!/bin/sh
#SBATCH --job-name=freebayes
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --time=24:00:00
#SBATCH --mem=125gb
#SBATCH --output=freebayes.%J.out
#SBATCH --error=freebayes.%J.err
#SBATCH --account=rrg-ben

module load StdEnv/2023 freebayes/1.3.10
module load tabix
# sbatch 2025_freebayes.sh ref listofbamz bedfile > multi_sample_results.vcf
freebayes -f ${1} -L ${2} -t ${3} --min-mapping-quality 30 --min-base-quality 20 --min-alternate-count 2 | bgzip > multi_sample_results_${3}.vcf.gz
tabix -p vcf multi_sample_results_${3}.vcf.gz
```


# Freebayes array (didn't work)
Now use this command to make a bunch of smaller regions that will have the prefix "part_". You need to adjust the "109" and "110" so that the number of rows in each of the resulting part_ files is less than 10000 (the MaxArraySize).


Before you run the script below, you need to make a bash variable that is equal to the number of rows in  your "part_" file:
```
N=$(wc -l < regions.txt)
```
Then you can run this script and no need to specify the length of the array because it is an environmental variable now:
```
sbatch ../../ben_scripts/2026_freebayez_array.sh ../Z23349_male_spades_assembly/Z23349_male_spades_assembly/scaffolds.fasta bamfilez_list.txt part_9019
```
Here is the freebayes array script:
```
#!/bin/sh
#SBATCH --job-name=freebayes
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --time=168:00:00
#SBATCH --mem=16G
#SBATCH --output=freebayes.%J.out
#SBATCH --error=freebayes.%J.err
#SBATCH --account=rrg-ben

module load freebayes/1.3.7

# make a regions file first in the same directory as you are launching the command like this:
# module load samtools
# samtools faidx reference
# module load freebayes/1.3.7
# fasta_generate_regions.py reference.fai 1000000 > regions.txt

# Determine number of regions
# N=$(wc -l < part_XXX.txt)

# sbatch -array=1-${N} 2025_freebayes_parrallel.sh ref listofbamz.txt regions


REF=$1
BAMLIST=$2
REGIONS=$3
REGION=$(sed -n "${SLURM_ARRAY_TASK_ID}p" "$REGIONS")
REGION_SAFE=$(echo "$REGION" | sed 's/:/_/g')
echo "Processing region: $REGION"

freebayes \
    -f "$REF" \
    -L "$BAMLIST" \
    -r "$REGION" \
    --min-mapping-quality 30 \
    --min-base-quality 20 \
    --min-alternate-count 2 \
    > multi_sample_results_${REGION_SAFE}.vcf

```

# Parsetab after freebayes

Need to swap out missing genotypes that look like this './' for ones that look like this './.'
```
sed -i 's/ \.\// \.\/\./g' cliv_WGS_mapped_to_clivref_multi_sample_results.vcf.gz.tab
```
Remember to usw ctrl-v+tab to insert two tabs in the line above (before the first period in the search and in the replace)

# Show lines with >5 samples and Sex_specific_heteroz:
```
grep 'Sex_specific_het' temp.tab_parsetabout.txt |awk -F'\t' '$5 > 5 && $6 > 5'
```

# samtools quickcheck
```
samtools quickcheck -v *.bam > bad_bams.fofn   && echo 'all ok' || echo 'some files failed check, see bad_bams.fofn'
```


# md5sum.md
```
md5sum *
cat *.md5 >md5z
md5sum -c md5z
```
# tar files

```
for dir in FILENAME; do base=$(basename "$dir"); tar -czf "${base}.tar.gz" --remove-files "$dir"; done
```

# rsync files
```
rsync -axvH --no-g --no-p /archive/ben/z*.tar.gz ben@gra-dtn1.computecanada.ca:/nearline/def-ben/archive/
```

# remove a site using a tab delimted file (chrXXX posXX). The carrot before the file name means it will be removed.

```
bcftools filter -T ^chr02a_99399031.exclude FandM_chr02a_BSQR_jointgeno_allsites_filtered_SNPsonly.vcf2.gz -o FandM_chr02a_BSQR_jointgeno_allsites_filtered_SNPsonly_no_chr02a_99399031.vcf.gz
```

# touch files 
```
cp /scratch/scratch_to_delete/ben temp
sed -i 's/\/lustre04//g' temp
cut -d"," -f1 temp > tempp
sed -i 's/"//g' tempp
<tempp xargs -d'\n' touch
```
On beluga:
```
cut -f1 -d "," /scratch/to_delete/ben > temp.txt
sed -i -e 's/"//g' temp.txt
<temp.txt xargs -d'\n' touch
```


# fix permissions
```
cd ~/projects/
chgrp -R rrg-ben rrg-ben/ben
chgrp -R def-ben def-ben/ben
chmod -R g+s rrg-ben/ben/
chmod -R g+s def-ben/ben/
```
# install perl modules
I think this works now:
```
module load StdEnv/2023 perl/5.36.1
cpan install List::MoreUtils
```
this is the old version:
```
module load StdEnv/2020 perl/5.30.2
cpan
o conf mbuildpl_arg "--install_base ~/projects/rrg-ben/ben/perl5"
o conf makepl_arg "PREFIX=~/projects/rrg-ben/ben/perl5"
o conf prefs_dir "~/projects/rrg-ben/ben/.cpan/prefs"
o conf commit
install File::ShareDir::Install
```
and now just this:
```
cpan install ExtUtils::MakeMaker
```
# Install perl modules on laptop
```
sudo cpan Statistics::Descriptive
```

# Install R packages from git
I've had a few problems with pat requirements; try this first
```
gitcreds::gitcreds_delete()
```
and then this in RStudio:
```
remotes::install_github("https://github.com/clauswilke/colorblindr")
```

# Install R packages locally on computecanada

load R:
```
module load  StdEnv/2020 r/4.3.1
```
Make a directory for packages for a specific version of R (currently 4.3.1):
```
mkdir -p ~/.local/R/$EBVERSIONR/
```
Add this path to the R_lib variable:
```
export R_LIBS=~/.local/R/$EBVERSIONR/
```
Install packages:
```
R CMD INSTALL -l '~/.local/R/4.3.1/' ggplot2_3.4.2.tar.gz
```
or within R:
```
install.packages('tidyverse', dependencies=TRUE, type="source")
```

# Downloading from SRA db
```
module load StdEnv/2020 gcc/9.3.0 'sra-toolkit/3.0.0'
fasterq-dump SRR6347841 SRR6347842 SRR6347843 SRR6347844 SRR6347845 SRR6347846 SRR6347847 SRR6347848 SRR6347849 SRR6347850
```
# get max of column 4 in a file (file) with a header on the first line:
```
sed '1d' file |  awk '$4 > max { max = $4; output = $4 } END { print output }'
```
# Install python modules using pip
```
# to run pip
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
deactivate
```
# getting quota for nearline
```
lfs quota -hg rrg-ben /nearline
```

# Uploading files to NCBI using aspera

Best is now ncbi supports sftp. So we can do this directly from nibi. Navigate to a directory with all the fq.gz files and only these files Then type this (you will need the password provided by NCBI when the metadata were uploaded):
```
sftp subftp@sftp-private.ncbi.nlm.nih.gov
sftp> cd uploads/evansb_mcmaster.ca_4GYExljV
sftp> mkdir SUB123456_related_data
sftp> cd SUB123456_related_data
sftp> put *
```

I previously have been using Fetch and Cyberduck but this takes forever because one needs to download files locally and then upload them to NCBI

Instead best to use Aspera, which can be installed and run directly on computecanada:

Easiest to use a module 

```
 module load ascp/3.5.4
```
Or
```
https://docs.alliancecan.ca/wiki/Transferring_files_with_Aspera_Connect/ascp
```
This command worked for me, but only when I was logged into gra-dtn1 (and not graham):

```
ascp -i /home/ben/projects/rrg-ben/ben/aspera/aspera.openssh -QT -l100m -k1 -d /home/ben/projects/rrg-ben/ben/aspera/Silurana/ subasp@upload.ncbi.nlm.nih.gov:uploads/evansb_mcmaster.ca_QL5zT65r
```

# Problems with group ownership

First identify problem files:
```
lfs find ~/projects/*/ -group $USER
```
then for each one type this:
```
chown -h -R $USER:rrg-ben path_and_filename
```
where path_and_filename are the problem ones reported in the first command.  Additional details are here:
https://docs.alliancecan.ca/wiki/Frequently_Asked_Questions#sbatch:_error:_Batch_job_submission_failed:_Socket_timed_out_on_send/recv_operation

# Paste tab in terminal
To temporarily allow pasting tabs in bash, run:
```
bind '"\t":self-insert'
```
To re-enable tab completion, run:
```
bind '"\C-i":complete'
```

# Pip install with numpy
```
[~] $ module load StdEnv/2023 python/3.13.2
[~] $ virtualenv /home/$USER/my_venv
[~] $ source /home/$USER/my_venv/bin/activate
(my_venv) [~] $ pip install --config-settings="--prefix=/home/ben/projects/rrg-ben/ben/2025_allo_PacBio_assembly/" git+https://github.com/deeptools/deepTools.git
```
# Convert ora to fastq  

download ora which has the refbin included. It is here:

```
/home/ben/projects/rrg-ben/ben/2026_fraseri_WGS/YWB8BY4/EVA35457.20260603/20260522_LH00600_0123_B23WKHVLT4/orad.2.7.0.linux
```
enter the directory and type this:
```
./orad --ora-reference oradata/ ../BJE4203_S122_L006_R1_001.fastq.ora
```

this did not work because can't find the refbin
```
module load orad/2.6.1
orad --ora-decompress true --ora-input <input_file>.fastq.ora --ora-reference /path/to/ora-reference --output-directory <output_directory>
```
# Count files in current directory
```
find . -type f | wc -l
```
# Merging small scaffolds

For XC, there are several large scaffolds and many many small onez. I first make a file with only small ones like this:
```
grep -n "JBJNIE010000020.1" cliv_male_GCA_046118455.1_ASM4611845v1_genomic.fa
```
which told me that the scaffolds start on line 30143520
and then
```
tail -n +30143520 cliv_male_GCA_046118455.1_ASM4611845v1_genomic.fa > cliv_male_GCA_046118455.1_ASM4611845v1_genomic_scaffoldz_only.fa
```
Then I merged them like this:
```
(echo ">merged_sequence"
grep -h -v '^>' cliv_male_GCA_046118455.1_ASM4611845v1_genomic_scaffoldz_only.fa | tr -d '\n' | fold -w 80) > merged.fasta
```

# making bed filez (zero based coordinartes) from ref with many scaffolds
The end position can match the dict file because the end position of the bed file is not used (and would be one more than the actual end according to zero coordinates).
```
sed -i 's/SN://g'  ../Z23349_male_spades_assembly/Z23349_male_spades_assembly/scaffolds.bed
sed -i 's/	LN:/	0	/g'  ../Z23349_male_spades_assembly/Z23349_male_spades_assembly/scaffolds.bed
```
subtract 1 from end coordinate and replace space:
```
awk '{$3=$3-1; print}' scaffolds.bed > tmp1 && mv tmp1 scaffolds.bed
sed -i 's/ 0 /       0       /g' scaffolds.bed
```
```
split -n l/100 ../Z23349_male_spades_assembly/Z23349_male_spades_assembly/scaffolds.bed part_
```

