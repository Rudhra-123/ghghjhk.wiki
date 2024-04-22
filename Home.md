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
