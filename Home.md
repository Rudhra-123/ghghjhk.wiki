Go to core>resources>views>ttemplates>basic>markets.blade.php

change div to end

```
  <div class="odd-list__body">
                    <div class="odd-list__body-content">
                        <div class="odd-list__title">@lang('Markets')</div>
                        {{-- <body style="display: flex; justify-content: center; align-items: center; height: 10vh;">
                            <button style="background-color: #72BBEF; color: white; padding: 1px 3px; border: none; border-radius: 5px; margin-left:190px; margin-right:30px">Yes</button>
                            <button style="background-color: #FAA9BA; color: white; padding: 1px 3px; border: none; border-radius: 5px; margin-right:100px;">No</button> --}}
                        @php $counter = 0; @endphp
                        <div class="row" >
                            <div class="col-md-6">
                                @forelse ($game->questions as $question)
                                    @if ($counter % 2 == 0)
                                        <div id="question-{{ $question->id }}" class="@if ($question->locked) locked @endif" style="font-weigth:12px; border-radius:4px; display:inline-block;">
                                            <button type="button" style="padding: 2px 5px; border: none; font-size: 12px; background-color:#BD2525; color:white;" data-bs-toggle="collapse" data-bs-target="#question-{{ $question->id }}" aria-expanded="true">
                                                {{ __($question->title) }}
                                            </button>
                                            <div id="question-{{ $question->id }}" style="display: inline-block; padding: 0;">
                                                {{-- <ul class="list list--row odd-list__options" style="display: inline-block; padding: 0; width:15vw;"> --}}
                                                    @php $i = 0; @endphp
                                                    @forelse ($question->options as $option)
                                                        @php
                                                            $optionColor = ($i == 0) ? '#72BBEF' : '#FAA9BA';
                                                            $i++;
                                                        @endphp
                                                        <li style="display: inline-block; margin-right: 10px; margin-bottom: 5px; padding-left:5px">
                                                            <button class="odd-list__option oddBtn" style="background-color: {{ $optionColor }};padding: 2px 5px; border: none; font-size: 12px;width:auto;@if (in_array($option->id, $optionsId)) active @endif @if ($option->locked) locked @endif" data-option_id="{{ $option->id }}">
                                                                <span class="odd-list__option-text">{{ __($option->name) }}</span>
                        
                                                                <span class= "odd-list__option-ratio" style="justify-content: center " >{{ rateData($option->odds) }}</span>
                                                            </button>
                                                        </li>
                                                        @if ($i == 2) <!-- Break loop after two options -->
                                                            @break
                                                        @endif
                                                    @empty
                                                        <small class="text-muted"> @lang('No odds available for now')</small>
                                                    @endforelse
                                                {{-- </ul> --}}
                                            </div>
                                        </div>
                                    @endif
                                    @php $counter++; @endphp
                                @empty
                                    <div class="empty-message mt-3">
                                        <img class="img-fluid" src="{{ asset($activeTemplateTrue . '/images/empty_message.png') }}" alt="@lang('image')">
                                        <p>@lang('No markets available for now')</p>
                                    </div>
                                @endforelse
                            </div>
                            <div class="col-md-6">
                                @forelse ($game->questions as $question)
                                    @if ($counter % 2 != 0)
                                        <div id="question-{{ $question->id }}" class="@if ($question->locked) locked @endif" style="font-weigth:12px; border-radius:4px; display:inline-block;">
                                            <button type="button" style="padding: 2px 5px; border: none; font-size: 12px;background-color:#BD2525;color:white;
                                            " data-bs-toggle="collapse" data-bs-target="#question-{{ $question->id }}" aria-expanded="true">
                                                {{ __($question->title) }}
                                            </button>
                                            <div id="question-{{ $question->id }}" style="display: inline-block; padding: 0;">
                                                {{-- <ul class="list list--row odd-list__options" style="display: inline-block; padding: 0; width:15vw;"> --}}
                                                    @php $i = 0; @endphp
                                                    @forelse ($question->options as $option)
                                                        @php
                                                            $optionColor = ($i == 0) ? '#72BBEF' : '#FAA9BA';
                                                            $i++;
                                                        @endphp
                                                        <li style="display: inline-block; margin-right: 10px; margin-bottom: 5px; padding-left:6px">
                                                            <button class="odd-list__option oddBtn" style="background-color: {{ $optionColor }};padding: 2px 5px; border: none; font-size: 12px; width:auto;@if (in_array($option->id, $optionsId)) active @endif @if ($option->locked) locked @endif" data-option_id="{{ $option->id }}">
                                                                <span class="odd-list__option-text">{{ __($option->name) }}</span>
                                                                <span class= "odd-list__option-ratio" style="justify-content: center">{{ rateData($option->odds) }}</span>
                                                            </button>
                                                        </li>
                                                        @if ($i == 2) <!-- Break loop after two options -->
                                                            @break
                                                        @endif
                                                    @empty
                                                        <small class="text-muted"> @lang('No odds available for now')</small>
                                                    @endforelse
                                                {{-- </ul> --}}
                                            </div>
                                        </div>
                                    @endif
                                    @php $counter++; @endphp
                                @empty
                                    <div class="empty-message mt-3">
                                        <img class="img-fluid" src="{{ asset($activeTemplateTrue . '/images/empty_message.png') }}" alt="@lang('image')">
                                        <p>@lang('No markets available for now')</p>
                                    </div>
                                @endforelse
                            </div>
                        </div>
                    </div>
                </div>

                <style>
 
    /* Adjust button width for smaller screens */


    @media only screen and (max-width: 700px) {
        .odd-list__body-content button[type="button"],
        .odd-list__body-content .odd-list__option {
            width:100vw; /* Change button width to 100% for smaller screens */
        }
    }
    @media only screen and (max-width: 768px) {
        .odd-list__body-content button[type="button"],
        .odd-list__body-content .odd-list__option {
            width:28.25vw; /* Change button width to 100% for smaller screens */
        }
    }

    /* Adjust button width for tablets */
    @media only screen and (min-width: 769px) and (max-width: 1024px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 8vw; /* Change button width to 45% for tablets */
    }
}

@media only screen and (min-width: 800px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 30vw; /* Change button width to 45% for tablets */
    }
}

@media only screen and (min-width: 900px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 33vw; /* Change button width to 45% for tablets */
    }
}


@media only screen and (min-width: 1024px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 6.75vw; /* Change button width to 45% for tablets */
    }
}


@media only screen and (min-width: 1100px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 9vw; /* Change button width to 45% for tablets */
    }
}



@media only screen and (min-width: 1200px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 13.75vw; /* Change button width to 45% for tablets */
    }
}

@media only screen and (min-width: 1300px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 15vw; /* Change button width to 45% for tablets */
    }
}

@media only screen and (min-width: 1400px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 18vw; /* Change button width to 45% for tablets */
    }
}

@media only screen and (min-width: 1440px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 19vw; /* Change button width to 45% for tablets */
    }
}


@media only screen and (min-width: 1500px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 19vw; /* Change button width to 45% for tablets */
    }
}

@media only screen and (min-width: 1600px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 21vw; /* Change button width to 45% for tablets */
    }
}

@media only screen and (min-width: 1700px) {
    .odd-list__body-content button[type="button"],
    .odd-list__body-content .odd-list__option {
        width: 23vw; /* Change button width to 45% for tablets */
    }
}


    /* Adjust button width for larger screens */
    @media only screen and (min-width: 1850px) {
        .odd-list__body-content button[type="button"],
        .odd-list__body-content .odd-list__option {
            width: 25.35vw; /* Allow button width to adjust based on content for larger screens */
        }
    }
</style>

                
                

            </div>
        </div>
    </div>
@endsection


```

CHANGE COLOR TO GREY
bet2\core\resources\views\templates\basic\partials\bet_slip.blade.php
```
div class="betslip">
    <div class="betslip__head" style="background: #808080">
        <h6 class="m-0 text-white"> <i class="fa-thin fa-clipboard-list-check"></i> @lang('Bet Slip')</h6>
    </div>

    <div class="list-group bet-type" >
        <button class="bet-type__btn active bet-tab-single betTypeBtn" style="background: #808080" data-type="{{ Status::SINGLE_BET }}" type="button">@lang('Single Bet')</button>
        <button class="bet-type__btn bet-tab-multi betTypeBtn" style="background: #808080" data-type="{{ Status::MULTI_BET }}" type="button">@lang('Multi Bet')</button>
    </div>

```

core\resources\views\templates\basic\layouts\bet.blade.php
```
@extends($activeTemplate . 'layouts.app')
@section('content')
    <header class="header-primary" style="background: #808080">
        <div class="container-fluid">
            @include($activeTemplate . 'partials.header')
        </div>
    </header>
    <main class="home-page">
        @include($activeTemplate . 'partials.category')
        <div class="sports-body">
            <div class="container-fluid">
                <div class="row g-3">
                    @yield('bet')

                    {{-- Footer Start --}}
                    <div class="col-12">
                        <div class="footer footer--light">
                            @include($activeTemplate . 'partials.footer_top')
                        </div>
                    </div>

                    <div class="col-12">
                        <div class="footer-bottom">
                            <div class="container-fluid">
                                @include($activeTemplate . 'partials.footer_bottom')
                            </div>
                        </div>
                    </div>
                    {{-- Footer End --}}

                </div>
            </div>
        </div>
        @include($activeTemplate . 'partials.bet_slip')
        @include($activeTemplate . 'partials.mobile_menu')
    </main>
@endsection

bet2\core\resources\views\templates\basic\partials\header.blade.php

```
     <div class="header-fluid-custom-parent" style="background: #808080">

        <div class="logo">
            <a href="{{ route('home') }}">
                <img class="img-fluid" src="{{ getImage(getFilePath('logoIcon') . '/logo.png') }}" alt="@lang('logo')">
            </a>
        </div>
```
bet2\core\resources\views\templates\basic\markets.blade.php
##Added button yes and no
##Replace the whole blade file with this code
```

<!-- Include the necessary scripts -->
<!-- <script src="https://js.pusher.com/7.0/pusher.min.js"></script> -->
<!-- <script src="https://cdn.jsdelivr.net/npm/laravel-echo@1.11.2/dist/echo.iife.js"></script> -->
<!-- <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script> -->
<!-- <script src="https://js.pusher.com/8.2.0/pusher.min.js"></script> -->


@extends($activeTemplate . 'layouts.bet')
@section('bet')
@php
$optionsId = collect(session()->get('bets'))
->pluck('option_id')
->toArray();
@endphp
<div id="market"></div>
<div class="odd-list pt-0">
    <div class="row gx-0 pd-lg-15 gx-lg-3 gy-3">
        <div class="col-12">
            <div class="odd-list__head">
                <div class="odd-list__team">
                    <div class="odd-list__team-name">{{ __($game->teamOne->name) }}</div>
                    <div class="odd-list__team-img">
                        <img class="odd-list__team-img-is" src="{{ $game->teamOne->teamImage() }}" alt="image" />
                    </div>
                </div>

                <div class="odd-list__team-divide">@lang('VS')</div>

                <div class="odd-list__team justify-content-end">
                    <div class="odd-list__team-img">
                        <img class="odd-list__team-img-is" src="{{ $game->teamTwo->teamImage() }}" alt="image" />
                    </div>
                    <div class="odd-list__team-name">{{ __($game->teamTwo->name) }}</div>
                </div>
            </div>
        @if ($game->scorea || $game->scoreb)
            <div class="accordion-collapse collapse show">
                <div class="accordion-body">
                    <ul class="list list--row odd-list__options">
                        <li>
                            <button class="odd-list__option oddBtn" data-option_id="">
                                <b>{{$game->teamOne->name}}</b> {{$game->scorea}}
                            </button>
                        </li>
                        <li>
                            <button class="odd-list__option oddBtn" data-option_id="">
                                <b>{{$game->teamTwo->name}}</b> {{$game->scoreb}}
                            </button>
                        </li>
                    </ul>
                </div>

            </div>
            @endif
            <div class="odd-list__body">
                <div class="odd-list__body-content">
                    <div class="odd-list__title">@lang('Markets')</div>

                    {{-- {{ADDED BUTTON YES NO}} --}}
                    <div style="display: flex; justify-content: center;">
                        <button style="color: black; padding: 1px 3px; border: none; border-radius: 5px; margin-left: 55%;  flex-grow: 0;">Yes</button>
                        <button style=" color: black; padding: 1px 3px; border: none; border-radius: 5px; flex-grow: 0;margin-left: 20%; ">No</button>
                    </div>
                    
                    
                    @forelse ($game->questions as $question)
                    @if (!$question->locked)
                    <div class="accordion accordion--odd">
                        <div @if ($question->locked) class="locked" @endif style="flex: 1;">
    <div style="display: flex; flex-wrap: nowrap; margin-top: 10px;width: 110%; ">
        <button type="button" data-bs-toggle="collapse" data-bs-target="#question-{{ $question->id }}" aria-expanded="true" style="width: 50%;background-color: #FFFFFF;border-radius:10px;margin-bottom:10px;"> <!-- Adjusted width to 50% -->
            {{ __($question->title) }}
        </button>
        <div id="question-{{ $question->id }}" class="accordion-collapse collapse show" style="width: 40%; margin-left:1%;"> <!-- Adjusted width to 50% -->
            <ul class="list list--row odd-list__options" style="display: flex; flex-wrap: nowrap;">
                @php $i = 0; @endphp
                @forelse ($question->options as $index => $option)
                @php
                $optionColor = ($i % 2 == 0) ? '#72BBEF' : '#FAA9BA';
                $i++;
                 @endphp
                    @if ($index < 2) <!-- Check if the index is less than 2 -->
                        <li style="width:950px; margin-right: 10px; margin-bottom: 10px;"> <!-- Adjusted width to 25% -->
                            <button class="odd-list__option oddBtn @if (in_array($option->id, $optionsId)) active @endif @if ($option->locked) locked @endif" data-option_id="{{ $option->id }}" style="background-color: {{ $optionColor }};">
                                <span class="odd-list_option-text">{{ __($option->name) }}</span>
                                <span class="odd-list__option-ratio">{{ rateData($option->odds) }}</span>
                            </button>
                        </li>
                    @endif
                @empty
                @endforelse
            </ul>
        </div>
    </div>
</div>

                    </div>
                  
                  
                  
                  
                  

                  
                  
                    @endif
                    @empty
                    <div class="empty-message mt-3">
                        <img class="img-fluid" src="{{ asset($activeTemplateTrue . '/images/empty_message.png') }}" alt="@lang('image')">
                        <p>@lang('No markets available for now')</p>
                    </div>
                    @endforelse
                </div>
            </div>
        </div>
    </div>
</div>
@endsection
<!-- @push('meta')
    <meta http-equiv="refresh" content="30">
@endpush -->
```
