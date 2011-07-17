Here is a list of life science focussed applications that I know about that run on [[AWS|http://aws.amazon.com]] or [[Amazon Elastic MapReduce|http://aws.amazon.com/elasticmapreduce]].  Note that Elastic MapReduce apps can be run on a "roll it yourself" Hadoop cluster on EC2 as well

*Feel free to fork this and send me pull requests.*

* Application: [[NCBI BLAST|http://blast.ncbi.nlm.nih.gov/Blast.cgi]]
 	* Type: AMI
	* AMI ID: Updated often (sometimes daily)
	* Notes: Official NCBI Blast AMI. Daily snapshot of NCBI BLAST with current data.  Search for BLAST and choose the latest AMI from NCBI.

* Application: [[Galaxy|http://bitbucket.org/galaxy/galaxy-central/wiki/cloud]]
 	* Type: AMI
	* AMI ID: ami-9724c7fe & ami-1430d27
	* Notes: One stop shop for sequence analysis from Anton Nekurotenko at Penn State and James Taylor from Emory.  Also take a look at http://usegalaxy.org/cloud

* Application: [[Crossbow|http://bowtie-bio.sourceforge.net/crossbow/index.shtml]]
	* Type: AMI, Elastic MapReduce
	* AMI ID: ami-6aa34003 & ami-f85fbf91
	* Notes: From Ben Langmead and Michael Schatz.  Combines Bowtie & SoapSNP.  Optimized as an Elastic MapReduce application

* Application: [[Cloudburst|http://sourceforge.net/apps/mediawiki/cloudburst-bio/index.php?title=CloudBurst]]
	* Type: Elastic MapReduce
	* Notes: From Mike Schatz.  RMAP-like read mapping Hadoop application
	
* Application: [[Myrna|http://bowtie-bio.sourceforge.net/myrna/index.shtml]]
	* Type: Elastic MapReduce
	* Notes: From Ben Langmead.  Includes a [[Web-UI|http://bio-cloud-1449786154.us-east-1.elb.amazonaws.com/cgi-bin/myrna.pl]]
	
* Application: [[Clovr|http://clovr.org]]
	* Type: AMI
	* AMI ID: ami-59a34d30
	* Notes: CloVR is a virtual applicance that integrates genomics tools by providing a set of push-button pipelines for applications in viral, prokaryotic, metagenomic and eukaryotic sequencing projects
	
* Application: [[BioPerl Max|http://fortinbras.us/bioperl-max/]]
	* Type: AMI
	* AMI ID: ami-1ad03273
	* Notes: From Fortinbras
	
* Application: [[VIPDAC|http://github.com/mcwbbc/vipdac/]]
	* Type: AMI
	* AMI ID: ami-52f5123b
	* Notes: From Simon Twigger et al at MCW

* Application: [[Cloud BioLinux|http://www.cloudbiolinux.com/]] 
	* Type: AMI
	* AMI ID: ami-6953b200
	* Notes: From JCVI and others.  Contains a variety of tools, including Celera Assembler, HMMer, EMBOSS, Jalview]]  Also see [[here|http://www.jcvi.org/cms/research/projects/jcvi-cloud-biolinux/overview/]]
	
* Application: [[Bionimbus|http://www.bionimbus.org/bionimbus-machine-images/]]
	* Type: AMI
	* AMI ID: ami-aead58c7
	* Notes: Bionimbus is a cloud-based system for managing, analyzing and sharing genomic data.  Comes from the Open Cloud Consortium
	
* Application: [[Superfamily|http://supfam.org/SUPERFAMILY/]]
	* Type: AMI
	* AMI ID: [[Please see|http://supfam.org/SUPERFAMILY/downloads.html#AWS]]
	* Notes: Free for academic and commercial use.  Need to register for a license first.

* Application: [[Cloud-Coffee|http://www.tcoffee.org/homepage.html]]
	* Type: AMI
	* AMI ID: AMIs described in the paper don't seem to work.  Contact authors
	* Notes: [[Paper|http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2905555/]]

* Application: [[BioNimbus AMI|http://www.bionimbus.org/]]
	* Type: AMI
	* AMI ID: ami-aead58c7
	* Notes: [[About Bionumbus|http://www.bionimbus.org/using-bionimbus/]].  The EC2 AMI has a lot of common peak calling pipelines

* Application: [[CloudAligner|http://www.biomedcentral.com/1756-0500/4/171]]
	* Type: Hadoop Application, Elastic MapReduce
	* Notes: Similar to CloudBurst.  Application [[jarfile|http://www.biomedcentral.com/imedia/1314002783548898/supp1.jar]]

* Application: [[CRdata|http://www.crdata.org/]]
	* Type: Open Source Service
	* Notes: [[Source Code|https://github.com/seerdata/crdata]], [[Paper|http://bioinformatics.oxfordjournals.org/content/early/2011/06/17/bioinformatics.btr364.abstract]]
	
* Application: [[SeqWare|http://sourceforge.net/apps/mediawiki/seqware/index.php?title=Main_Page]]
	* Type: AMI
	* AMI ID: ami-f27a8d9b
	* Notes: [[Using Seqware on EC2|http://sourceforge.net/apps/mediawiki/seqware/index.php?title=Using_SeqWare_on_EC2]].  Uses StarCluster to run on EC2.  There is also a [[paper|http://www.biomedcentral.com/1471-2105/11/S12/S2]] on the SeqWare query engine, which uses HBase.  SeqWare is supported by [[Nimbus Informatics|http://nimbusinformatics.com/]].
		
* Application: [[DNAnexus|http://dnanexus.com]]
	* Type: Commercial Service
	* Notes: "DNAnexus  combines the scalability of the cloud with advanced sequence analysis and Web 2.0 technologies to provide a powerful, intuitive environment for next-generation DNA sequence analysis."
	
* Application: [[Spiral Genetics|http://spiralgenetics.com]]
	* Type: Commercial Service
	* Notes: "Spiral is a genetic analysis software platform that puts the power of cloud computing at the fingertips of any genetic researcher. Our platform focuses on solving the most computationally challenging analysis, whole genome analysis."
	
* Application: [[SeqCentral|http://seqcentral.com]]
	* Type: Commercial Service
	* Notes: "SeqCentral, LLC, aims to provide and harness the high-performance computational power of the cloud as a usable, collaborative, online service to all members of the computational genomics community."

* Application: [[Nimbus Informatics|http://nimbusinformatics.com/]]
	* Type: Commercial Service
	* Notes: "Nimbus Informatics is an end-to-end solution for sequence data management and analysis on the cloud."

* Application: [[Ion Flux|http://ionflux.com/]]
	* Type: Commercial Service
	* Notes: "The Ion Flux mission is to measure and catalog human genetic variation, assess its impact on human health, and transform the practice of medicine." Heavy users of Hadoop and work closely with the Ion Torrent system.
	



*Note that AMI ID's might be out of date as new AMIs are released*