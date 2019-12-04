U Andrzeja na komputerze tak się mongo odpala: /bin/mongodb/mongodb/usr/bin/mongod
Dobry python jest tu:                          /home/andrzej/Python-3.6.9/python

Statystyki funkcji w statement_utils: isPresentInSet: (24.11.2019)
isPresentInSet z elifem: elif single_tag in {'agh', 'akademia'} and tag in {'agh', 'uczelnia'}: 303/346
isPresentInSet z elifem: elif single_tag in {'agh', 'akademia', 'uczelnia'} and tag in {'agh', 'akademia', 'uczelnia'}: 305/346
isPresentInSet bezz elif: 300/346

isPresentInSet z ifem na początku:
NOT_MEANINGFUL = {'agh', 'akademia', 'uczelnia'}
if single_tag in NOT_MEANINGFUL:
    return False
306/346

complex intersectin z wykorzystaniem NOT_MEANINGFUL:
def complex_intersection(set1, set2):
    matched = 0
    for single_or_complex_tag in set1:
        single_tags = extract_single_tags(single_or_complex_tag)
        for single_tag in single_tags:
            if isPresentInSet(single_tag, set2):
                if single_tag in NOT_MEANINGFUL:
                    matched += 0.5
                else:
                    matched += 1
                break
    return matched
To dało 312/346 passed