열린옷장에서 사용하는 의류 바코드와 관련된 내용을 정리하도록 합니다.

# last code

```
[ last code ]
A0UJ
B0F9
C022
E0QD
H00O
J1MB
K0B3
O022
P1ES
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
    A => q{},
    B => q{},
    C => q{},
    E => q{},
    H => q{},
    J => q{},
    K => q{},
    O => q{},
    P => q{},
    S => q{},
    T => q{},
    W => q{},
);

my %code = (
    A => 0,
    B => 0,
    C => 0,
    E => 0,
    H => 0,
    J => 0,
    K => 0,
    O => 0,
    P => 0,
    S => 0,
    T => 0,
    W => 0,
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
