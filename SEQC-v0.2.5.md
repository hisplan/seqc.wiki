_** This instruction applies to SEQC v0.2.5_

## Prerequisite

### Docker

Install [Docker](https://www.docker.com/get-started) version 2 (Engine version 18+). You need at least macOS Sierra 10.12 or newer macOS such as Mojave.

### Python

Have Python 3 on your computer.

### AWS Credentials

Configure AWS credentials:

```bash
$ aws configure
```

Ensure the `.aws` directory (which contains your AWS credentials and configuration) is located at your home directory (e.g. `/home/john/.aws`)

Make sure your EC2 key pair file (*.pem) is NOT accessible by others. You can do this by running this command:

```bash
$ chmod 400 /path/my-key.pem
```

## How to Install

_Note that the steps described here are only tested on Mac._

Run the following commands from your Bash terminal:

```bash
export SEQC_VERSION="0.2.5"
docker pull hisplan/seqc:${SEQC_VERSION}
aws s3 cp s3://dp-lab-home/software/seqc-${SEQC_VERSION}.tar.gz .
mkdir seqc-${SEQC_VERSION}
tar xzf seqc-${SEQC_VERSION}.tar.gz -C seqc-${SEQC_VERSION}
cd seqc-${SEQC_VERSION}
```

If you run `tree`, you should see something like this:

```bash
$ tree
.
├── config
│   └── jobs.template.yml
├── seqc-submit.sh
├── seqc_submit_mjobs.py
└── show-ami-list.sh

1 directory, 4 files
```

## How to Submit Multiple Jobs (Multiple Samples)

### Input Configuration

Jump start by duplicating the template:

```bash
$ cp config/jobs.template.yml config/jobs.yml
```

Edit `jobs.yml`:

```bash
$ nano config/jobs.yml
```

```yaml
jobs:
  - job: 1
    ami-id: ${PLACE_AMI_ID_HERE}
    platform: ten_x_v2
    user-tags:
      Job: 1
      Project: 10178
      Sample: DEV_IGO_00001
    index: s3://seqc-public/genomes/hg38_long_polya/
    barcode-files: s3://seqc-public/barcodes/ten_x_v2/flat/
    genomic-fastq: s3://seqc-public/test/ten_x_v2/genomic/
    barcode-fastq: s3://seqc-public/test/ten_x_v2/barcode/
    upload-prefix: s3://dp-lab-home/chunj/seqc-test/ten_x_v2/seqc-results/
    output-prefix: test1
    email: jaeyoung.chun@gmail.com
    star-args: "runRNGseed=0"
  - job: 2
    ami-id: ${PLACE_AMI_ID_HERE}
    platform: ten_x_v2
    user-tags:
      Job: 2
      Project: 10178
      Sample: DEV_IGO_00002
    index: s3://seqc-public/genomes/hg38_long_polya/
    barcode-files: s3://seqc-public/barcodes/ten_x_v2/flat/
    genomic-fastq: s3://seqc-public/test/ten_x_v2/genomic/
    barcode-fastq: s3://seqc-public/test/ten_x_v2/barcode/
    upload-prefix: s3://dp-lab-home/chunj/seqc-test/ten_x_v2/seqc-results/
    output-prefix: test2
    email: jaeyoung.chun@gmail.com
    star-args: "runRNGseed=0"
```

Note that you must specify which SEQC AMI (Amazon Machine Image) to use via `ami-id`. If you do not know the AMI ID, you can run `show-ami-list.sh`. The recommended AMI (as of October 2, 2019) is `ami-0a4d2955fe21dee72`.

```bash
$ ./show-ami-list.sh
[
    {
        "ID": "ami-0530a8e9d69e60500",
        "Name": "seqc-v0.2.4_a1"
    },
    {
        "ID": "ami-05fd54e8d80f2665f",
        "Name": "seqc-v0.2.3-alpha.5_a1"
    },
    {
        "ID": "ami-0a4d2955fe21dee72",
        "Name": "seqc-v0.2.5_a2"
    }
]
```

If you want to specify any of the SEQC parameters, you can add a new line to the job description using the same format. For example, to specify `--min-poly-t=0` and `--no-filter-low-coverage`, add the following two lines:

```yaml
min-poly-t: "0"
no-filter-low-coverage: ""
```

### Job Submission

```bash
$ python seqc_submit_mjobs.py --help
usage: seqc_submit_mjobs.py [-h] --config PATH_YAML_INPUT --pem
                            PATH_EC2_KEYPAIR [--key-name EC2_KEYPAIR_NAME]
                            [--dry-run]

optional arguments:
  -h, --help            show this help message and exit
  --config PATH_YAML_INPUT, -c PATH_YAML_INPUT
                        path to jobs.yaml
  --pem PATH_EC2_KEYPAIR, -k PATH_EC2_KEYPAIR
                        path to AWS EC key pair file (*.pem)
  --key-name EC2_KEYPAIR_NAME, -n EC2_KEYPAIR_NAME
                        the name of your AWS EC2 key pair
  --dry-run             Dry run (i.e. don't actually submit the job)
```


```bash
$ python seqc_submit_mjobs.py \
    --pem ~/dpeerlab-chunj.pem \
    --config config/jobs.yml
```

```
./logs/jobs.001.log

SEQC: 2019-04-24 18:03:26: Created new security group: sg-0bea8fd60b2706360 (name=SEQC-7236908).
SEQC: 2019-04-24 18:03:27: Enabled ssh access via port 22 for security group sg-0bea8fd60b2706360
SEQC: 2019-04-24 18:03:28: instance i-0684839987b018f94 created, waiting until running
SEQC: 2019-04-24 18:03:44: instance i-0684839987b018f94 in running state
SEQC: 2019-04-24 18:03:44: connecting to instance i-0684839987b018f94 via ssh
SEQC: 2019-04-24 18:04:37: Formatting and mounting /dev/xvdf to /home/ec2-user
SEQC: 2019-04-24 18:04:40: Successfully mounted new volume onto /home/ec2-user.
SEQC: 2019-04-24 18:04:40: setting aws credentials.
SEQC: 2019-04-24 18:06:12: SEQC setup complete.
SEQC: 2019-04-24 18:06:12: instance login: ssh -i <path to your key file> ec2-user@18.232.114.70
SEQC: 2019-04-24 18:06:12: connecting to instance i-0684839987b018f94 via ssh
--
./logs/jobs.002.log

SEQC: 2019-04-24 18:06:24: Created new security group: sg-0dc16ec0bfe3c83cf (name=SEQC-2805718).
SEQC: 2019-04-24 18:06:25: Enabled ssh access via port 22 for security group sg-0dc16ec0bfe3c83cf
SEQC: 2019-04-24 18:06:26: instance i-0fb1b1a8ca8f9451e created, waiting until running
SEQC: 2019-04-24 18:06:42: instance i-0fb1b1a8ca8f9451e in running state
SEQC: 2019-04-24 18:06:42: connecting to instance i-0fb1b1a8ca8f9451e via ssh
SEQC: 2019-04-24 18:07:39: Formatting and mounting /dev/xvdf to /home/ec2-user
SEQC: 2019-04-24 18:07:42: Successfully mounted new volume onto /home/ec2-user.
SEQC: 2019-04-24 18:07:42: setting aws credentials.
SEQC: 2019-04-24 18:09:11: SEQC setup complete.
SEQC: 2019-04-24 18:09:11: instance login: ssh -i <path to your key file> ec2-user@3.81.41.55
SEQC: 2019-04-24 18:09:11: connecting to instance i-0fb1b1a8ca8f9451e via ssh
```

## Single-Nucleus RNA Sequencing

Everything is the same except the following three lines in YAML:

For human (hg38):

```yaml
  index: s3://seqc-public/genomes/hg38_long_polya_snRNAseq/
  filter-mode: snRNA-seq
  max-insert-size: 2304700
```

For mouse (mm38):

```yaml
  index: s3://seqc-public/genomes/mm38_long_polya_snRNAseq/
  filter-mode: snRNA-seq
  max-insert-size: 4434881
```
