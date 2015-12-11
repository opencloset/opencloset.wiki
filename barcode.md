열린옷장에서 사용하는 의류 바코드와 관련된 내용을 정리하도록 합니다.

# last code

```
[ last code ]
A0UJ
B0F9
C022
E0QD
H00O
J1RV
K0B3
O022
P1HK
S1N5
T0ZE
W01D
```

# 생성코드

```perl
#!/usr/bin/env perl

use 5.010;
use utf8;
use strict;
use warnings;

use Math::Fleximal;
use DDP;

my %last = (
    A => q{},              # 신발      / shoes
    B => q{},              # 블라우스  / blouse
    C => q{},              # 코드      / coat
    E => q{},              # 벨트      / belt
    H => q{},              # 모자      / hat
    J => q{},              # 자켓      / jacket
    K => q{},              # 스커트    / skirt
    O => q{},              # 원피스    / onepiece
    P => q{},              # 바지      / pants
    S => q{},              # 셔츠      / shirt
    T => q{},              # 타이      / tie
    W => q{},              # 조끼      / waistcoat
);

my %code = (
    A => 0,                 # 신발      / shoes
    B => 0,                 # 블라우스  / blouse
    C => 0,                 # 코드      / coat
    E => 0,                 # 벨트      / belt
    H => 0,                 # 모자      / hat
    J => 0,                 # 자켓      / jacket
    K => 0,                 # 스커트    / skirt
    O => 0,                 # 원피스    / onepiece
    P => 0,                 # 바지      / pants
    S => 0,                 # 셔츠      / shirt
    T => 0,                 # 타이      / tie
    W => 0,                 # 조끼      / waistcoat
);

my %next;

my @digits = ( 0 .. 9, 'A' .. 'Z' );

for my $k ( sort keys %code ) {
    my $n = $code{$k};

    my $last = Math::Fleximal->new( $last{$k}, \@digits );
    for ( 0 .. $n - 1 ) {
        my $code = Math::Fleximal->new($_)->change_flex( \@digits )->add($last)
            ->add( $last->one )->to_str;
        printf( "%s%03s\n", $k, $code );
        $next{$k} = $code;
    }
}
%next = ( %last, %next );

print STDERR "[ last code ]\n";
foreach my $k ( sort keys %next ) {
    print STDERR sprintf( "%s%03s\n", $k, $next{$k} );
}
```

# history

 * [#39](https://github.com/opencloset/opencloset/issues/39)   : 바코드 시스템 도입
 * [#454](https://github.com/opencloset/opencloset/issues/454) : 셔츠 500벌 바코드 생성
 * [#463](https://github.com/opencloset/opencloset/issues/463) : 구두 50개의 바코드 생성
 * [#469](https://github.com/opencloset/opencloset/issues/469) : 구두 300개, 벨트 300개 추가 코드 생성
 * [#475](https://github.com/opencloset/opencloset/issues/475) : 셔츠 500개 바코드 생성
 * [#549](https://github.com/opencloset/opencloset/issues/549) : 스커트 500벌 바코드 생성
 * [#581](https://github.com/opencloset/opencloset/issues/581) : 넥타이 코드 300개 및 바지코드 100개 신규 발급
 * [#589](https://github.com/opencloset/opencloset/issues/589) : 바지 바코드 129개 생성
 * [#590](https://github.com/opencloset/opencloset/issues/590) : 셔츠 바코드 100개 생성 
 * [#592](https://github.com/opencloset/opencloset/issues/592) : 자켓 바코드 100개 생성
 * [#631](https://github.com/opencloset/opencloset/issues/631) : 자켓 200개, 바지 코드 100개 생성