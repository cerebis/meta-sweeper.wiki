Help on module Art:

NAME
    Art

FILE
    /Users/cerebis/git/meta-sweeper/bin/Art.py

DESCRIPTION
    meta-sweeper - for performing parametric sweeps of simulated
    metagenomic sequencing experiments.
    Copyright (C) 2016 "Matthew Z DeMaere"
    
    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published
    by the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    This program is distributed in the hope that it will be useful, but
    WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.
    
    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <http://www.gnu.org/licenses/>.

CLASSES
    Art
    EmpDist
    SeqRead
    
    class Art
     |  Methods defined here:
     |  
     |  __init__(self, read_len, emp_dist, ins_prob, del_prob, max_num=2, seed=None, ref_seq=None)
     |  
     |  next_pair_indel_seq(self, template)
     |      Get a fwd/rev pair of reads for a template, where each read is sequenced off the ends.
     |      :param template: the target tempalte to sequencing fwd/rev
     |      :return: a dict {'fwd': SeqRead, 'rev': SeqRead}
     |  
     |  next_pair_simple_seq(self, template)
     |      Get a fwd/rev pair of simple error-free reads for a template, where each read is sequenced off the ends.
     |      :param template: the target tempalte to sequencing fwd/rev
     |      :return: a dict {'fwd': SeqRead, 'rev': SeqRead}
     |  
     |  next_read_indel(self)
     |      Create the next SeqRead and its accompanying quality scores. Position and direction are
     |      determined by uniform random seletion.
     |      
     |      :return: SeqRead
     |  
     |  next_read_indel_at(self, pos, plus_strand)
     |      Create a read with an already determined position and direction.
     |      :param pos: position for read
     |      :param plus_strand: True = forward, False = reverse
     |      :return: SeqRead
     |  
     |  next_read_indel_seq(self, template, plus_strand)
     |      Generate a read off a supplied target template sequence.
     |      :param template: the target template to sequence
     |      :param plus_strand: forward: True, reverse: False
     |      :return: SeqRead
     |  
     |  next_read_simple_seq(self, template, plus_strand, qual_val=40)
     |      Generate a simple error-free read and constant quality values.
     |      :param template: the target template to sequence
     |      :param plus_strand: forward: True, reverse: False
     |      :param qual_val: value of constant quality scores
     |      :return: SeqRead
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  make_mutable(input_seq)
     |      Pedantic method to assure that an input sequence is a mutable uppercase collection.
     |      :param input_seq: input sequence to make mutable
     |      :return: list of ch
     |  
     |  random_base(excl=None)
     |      Return a random selection of A,C,G or T. If specified, exclude one of the four.
     |      :param excl: a base to exclude from the draw
     |      :return: a random base.
     |  
     |  random_coin_toss()
     |      :return: True or False
     |  
     |  random_int(low, high)
     |      Random integer between low (incl) and high (excl)
     |      :param low:
     |      :param high:
     |      :return:
     |  
     |  random_unif()
     |      :return: Uniformly random value between 0 and 1.
     |  
     |  revcomp(seq)
     |      Reverse complement a string representation of a sequence. This uses string.translate.
     |      :param seq: input sequence as a string
     |      :return: revcomp sequence as a string
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  COMPLEMENT_TABLE = '\x00\x01\x02\x03\x04\x05\x06\x07\x08\t\n\x0b\x0c\r...
     |  
     |  RANDOM_STATE = <mtrand.RandomState object>
    
    class EmpDist
     |  Methods defined here:
     |  
     |  __init__(self, fname_first, fname_second, sep_quals=False)
     |      :param fname_first: file name of first read profile
     |      :param fname_second: file name of second read profile
     |      :param sep_quals: independent quality model per base (A,C,G,T)
     |  
     |  get_read_qual(self, read_len, is_first)
     |      Read qualities for a given read-length
     |      :param read_len: length of read to simulate
     |      :param is_first: first or second read
     |      :return: simulated qualities
     |  
     |  init_dist(self, fname_first, fname_second)
     |      Initialise the per-base_position distribution of quality scores
     |      :param fname_first: profile for first read
     |      :param fname_second: profile for second read
     |  
     |  read_emp_dist(self, hndl, is_first)
     |      Read an empirical distribution from a file.
     |      :param hndl: open file handle
     |      :param is_first: first or second read profile
     |      :return: True -- profile was not empty
     |  
     |  verify_length(self, length, is_first)
     |      Verify that profile and requested length are agreeable
     |      :param length: read length
     |      :param is_first: first or second read
     |      :return: True -- supported by profile
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  create(name, sep_quals=False)
     |      Instantiate a EmpDist with the specified profile name.
     |      :param name: empirically derived machine profile
     |      :param sep_quals: independent quality model per base (A,C,G,T)
     |      :return: instance of EmpDist
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  ALL_SYMB = set(['.', 'A', 'C', 'G', 'N', 'T'])
     |  
     |  A_SYMB = 'A'
     |  
     |  CMB_SYMB = '.'
     |  
     |  C_SYMB = 'C'
     |  
     |  FIRST = True
     |  
     |  G_SYMB = 'G'
     |  
     |  HIGHEST_QUAL = 80
     |  
     |  MAX_DIST_NUMBER = 1000000.0
     |  
     |  N_SYMB = 'N'
     |  
     |  PRIMARY_SYMB = set(['A', 'C', 'G', 'T'])
     |  
     |  PROB_ERR = [1.0, 0.7943282347242815, 0.6309573444801932, 0.50118723362...
     |  
     |  SECOND = False
     |  
     |  T_SYMB = 'T'
    
    class SeqRead
     |  Methods defined here:
     |  
     |  __init__(self, read_len, ins_prob, del_prob, max_num=2, plus_strand=None)
     |  
     |  __str__(self)
     |  
     |  clear(self)
     |      Clear the working internal collections.
     |  
     |  get_indel(self)
     |      Generate insertion and deletions
     |      :return: net change in length, i.e. insertion_length - deletion_length
     |  
     |  get_indel_2(self)
     |      Second method for creating indels. Called in some situations when the first method
     |      as returned an unusable result.
     |      :return: net change in length, i.e. insertion_length - deletion_length
     |  
     |  length(self)
     |      Return the actual length of the simulation result. This can be shorter than the requested
     |      length "read_len" due to short templates.
     |      :return: length of actual simulated sequence
     |  
     |  parse_error(self)
     |      When analyzed, sequences are potentially modified by the simulated quality scores.
     |      :return: number of modified bases.
     |  
     |  read_record(self, seq_id, desc='')
     |      Create a Biopython SeqRecord appropriate for writing to disk and matching the format
     |      generated by ART_illumina
     |      :param seq_id: sequence id for read
     |      :param desc: sequence description
     |      :return: Bio.SeqRecord
     |  
     |  ref2read(self)
     |      From the reference (mother) sequence, generating the read's sequence along
     |      with the indels.
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  read_id(ref_id, n)
     |      Create an id for this read, based on the mother sequence and an index. This follows ART_illumina
     |      practice.
     |      :param ref_id: mother sequence id
     |      :param n: an index for the read
     |      :return: a string id for this read

FUNCTIONS
    get_profile(name)
        Return the absolute path to a requested Illumina profile.
        :param name: the name of the profile.
        :return: absolute (full) path

DATA
    ILLUMINA_PROFILES = {'Emp100': ('Illumina_profiles/Emp100R1.txt', 'Ill...
    MODULE_PATH = '/Users/cerebis/git/meta-sweeper/bin'

