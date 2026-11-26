TART=ghana
BEAM=tart

all:
	APPTAINER_TMPDIR=~/tmp stimela run simple_recipe.yml tart=${TART}

beam:
	APPTAINER_TMPDIR=~/tmp stimela run spotless_beam.yml tart=${TART} beam=${BEAM}

clean:
	rm -rf *${TART}* 
	rm -f *.txt *.deps *.log

