# React Components 
### Listed below are all react components used to complete this project...
<details align="center 'open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#beach">Beach</a>
    </li>
    <li><a href="#beaches">Beaches</a></li>
    <li><a href="#creating-beach">Creating Beach Form</a></li>
    <li><a href="#beach-picture-slider">Beach Picture Slider</a></li>
    <li><a href="#editing-beach">Editing Beach Form</a></li>
    <li><a href="#footer">Footer</a></li>
    <li><a href="#home">Home Page</a></li>
    <li><a href="#login">Login</a></li>
    <li><a href="#navigation">Navigation Bar</a></li>
    <li><a href="#review-form">Review Form</a></li>
    <li><a href="#reviews">Reviews</a></li>
    <li><a href="#sing-up">Sign up</a></li>
  </ol>
</details>


## Beach 
```
export default function BeachId() {
  const history = useHistory();
  const dispatch = useDispatch();
  const { beachId } = useParams();


  const beach = useSelector(state=> state.beaches[beachId]);

  const sessionUser = useSelector(state => state.session.user);

  useEffect(() => {
    dispatch(thunkGetBeach(beachId))
  },[dispatch, beachId])

  const onDelete = async() => {
    await dispatch(thunkDeleteBeach(beachId))
    history.push('/beaches')
  }

  if(!beach){
    return null
  }

  if(!sessionUser) {
    return (
      <>
        <div className='beachDetails'>
          <img src={beach.coverImg} id='beachDetailImg' alt='beachImg'></img>
          <h1>{beach.title}</h1>
          <h2>{beach.city} {beach?.country}</h2>
          <p>{beach.description}</p>

        </div>
        <div className='reviews'>
          <Reviews />
        </div>
      </>
      )
  }

  return (
    <>
      <div className='beachDetails'>
        <>
          <img src={beach.coverImg} id='beachDetailImg' alt='beachImg'></img>
          <h1>{beach.title}</h1>
          <h2>{beach.city} {beach?.country}</h2>
          <p>{beach.description}</p>
        </>
        {sessionUser.id === beach.ownerId &&
          (
            <>
              <EditFormModal />
              <button
              onClick={onDelete}
              className='deleteBttn'
              >
                <i className="fa-solid fa-trash fa-lg"></i>
              </button>
            </>
          )
        }
      </div>
      <div className='reviews'>
        <Reviews />
      </div>
    </>
  )
}
```

## Beaches 
```
export default function Beaches() {
  const dispatch = useDispatch();



  useEffect(() => {
    dispatch(thunkGetAllBeaches())
  }, [dispatch])



  const beachArr = useSelector(state => Object.values(state.beaches))
  const sessionUser = useSelector(state => state.session.user);


  return (
    <>
      <h1 id="title"> Find your Beach </h1>
      <div id='beachCoverImg'>
        <img id='beachCovImg'src="https://i.postimg.cc/Kc0Jwx12/shelter-bnd-Xq-Ha-Qnw-U-unsplash.jpg" alt="beachCoverImg"></img>
      </div>
      {sessionUser &&
      <>
        <CreateBeachModal />
      </>
      }
      <div className='beachCard'>
        {beachArr.map(beach => {
          return (
            <Link to={`/beaches/${beach.id}`} id="beachLink" key={beach.id}>
              <div key={beach.id} className='beachContainer'>
                <img src={beach.coverImg} alt="coverImg" id="beachImg"></img>
                <h3 id="beachContentTitle">{beach.title}</h3>
                <p>{beach.city} {beach.country}</p>
              </div>
            </Link>
            )
          })
        }
      </div>
    </>
  )
}
```

## Creating Beach 
```
return (
    <>
      <section className="beachForm">
        <h1 id='beachFormTitle'>Create your very own beach!</h1>
        <form className="createNewBeach" onSubmit={handleSubmit}>
          {hasSubmitted && validationErrors.length > 0 && (
            <div className="errorHandling">
              <div className="errorTitle">
                The following errors were found 😡:
              </div>
              <ul className='errors'>
                {validationErrors.map((error) => (
                  <ul key={error} id="error">
                    <i className="fas fa-spinner fa-spin" id="spinner"></i>
                  {error}
                  </ul>
                ))}
              </ul>
            </div>
          )}
          <input
            type="text"
            placeholder="Image URL"
            value={coverImg}
            onChange={(e) => setCoverImg(e.target.value)}
          />
          <input
            type="text"
            placeholder="Title"
            value={title}
            onChange={(e) => setTitle(e.target.value)}
          />
          <textarea
            placeholder="Description of the beach 🌊"
            value={description}
            id='beachDescription'
            onChange={(e) => setDescription(e.target.value)}
          />
          <input
            type="text"
            placeholder="Address"
            value={address}
            onChange={(e) => setAddress(e.target.value)}
          />
          <input
            type="text"
            placeholder="City"
            value={city}
            onChange={(e) => setCity(e.target.value)}
          />
          <input
            type="text"
            placeholder="Country"
            value={country}
            onChange={(e) => setCountry(e.target.value)}
          />
          <input
            type="text"
            placeholder="ZipCode"
            value={zipCode}
            onChange={(e) => setZipCode(e.target.value)}
          />
          <button id="formBttn" type="submit">Create New Beach</button>
        </form>
      </section>
    </>
  );
}
```

## Beach Picture Slider 
```
return (
    <section className='slider'>
      <FaArrowAltCircleLeft className='leftArrow' onClick={prevSlide}/>
      <FaArrowAltCircleRight className='RightArrow' onClick={nextSlide}/>
      {SliderData.map((slide, index) => {
        return (
            <div className={index === current ? 'slide-active': 'slide'} key={index}>

              {index === current && (
                   <img src={slide.image} alt='travelImg' className='sliderImg'></img>
                )}
            </div>
          )
      })}
    </section>
  )
} 
```

## Editing beach 
```
 return (
    <>
      <section className="beachForm">
        <h1 id='beachFormTitle'>Editing {beach.title}</h1>
        <form className="createNewBeach" onSubmit={handleSubmit}>
          {hasSubmitted && validationErrors.length > 0 && (
             <div className="errorHandling">
              <div className="errorTitle">
                Wow there! Fix these up before you go 😉:
              </div>
              <ul className='errors'>
                {validationErrors.map((error) => (
                  <ul key={error} id="error">
                    <i className="fas fa-spinner fa-pulse" id="spinner"></i>
                  {error}
                  </ul>
                ))}
              </ul>
            </div>
          )}
          <input
            type="text"
            placeholder="Beach Image URL"
            value={coverImg}
            onChange={(e) => setCoverImg(e.target.value)}
          />
          <input
            type="text"
            placeholder="Title"
            value={title}
            onChange={(e) => setTitle(e.target.value)}
          />
          <textarea
            id='beachDescription'
            placeholder="Description of beach 🌊"
            value={description}
            onChange={(e) => setDescription(e.target.value)}
          />
          <input
            type="text"
            placeholder="Address"
            value={address}
            onChange={(e) => setAddress(e.target.value)}
          />
          <input
            type="text"
            placeholder="City"
            value={city}
            onChange={(e) => setCity(e.target.value)}
          />
          <input
            type="text"
            placeholder="Country"
            value={country}
            onChange={(e) => setCountry(e.target.value)}
          />
          <input
            type="text"
            placeholder="ZipCode"
            value={zipCode}
            onChange={(e) => setZipCode(e.target.value)}
          />
          <button id="formBttn" type="submit">Finish Editing</button>
        </form>
      </section>
    </>
  );
}
```

## Footer 
```
export default function Footer() {
  return (
    <footer className='footer'>
      <div className='footer-container'>
        <h2 className='footerTitle'>Connect with me:</h2>
        <a href="https://github.com/MDasch22" id='linkGit'>
          <i className="fa-brands fa-github fa-2xl" id="git"></i>
        </a>
        <a href='https://www.linkedin.com/in/michael-dasch-71b6a6187' id='linkedIn'>
          <i className="fa-brands fa-linkedin fa-2xl" id='linkIn'></i>
        </a>
      </div>
    </footer>
  )
}
```

## Home 
```
return (
    <div className='homePage'>
      <h1 className='homeTitle'> Welcome to Waveyy </h1>
      <div className='slider-content'>
        <BeachSlider slides={SliderData}/>
      </div>
      <div className='homeCard'>
        {beachArr.map(beach => {
          return (
              <Link to={`/beaches/${beach.id}`} id='cardLink'  key={beach.id}>
                <div className="homeBeachCard" key={beach.id}>
                  <div key={beach.id} className='homeContainer'>
                    <img src={beach.coverImg} alt="coverImg" id="beachHomeImg"></img>
                    <div id="beachDetails">
                      <h3 id="beachContent">{beach.title}</h3>
                      <p id="beachLocation">{beach.city} {beach.country}</p>
                    </div>
                  </div>
                </div>
              </Link>
            )
          })
        }
      </div>

    </div>
  )
}
```

## Login
```
 return (
    <form onSubmit={handleSubmit} className='loginForm'>
      <div id='loginGif'>
        <img id='loginGif' src="https://i.pinimg.com/originals/02/86/c9/0286c975356200b960862134bfc666e3.gif" alt="loginGif"/>
        <h2 className="loginTitle">Log in to Waveyy</h2>
      </div>
      <label id='signUpRed'>New to Waveyy?
        <Link id='signUpLink' to="/signup" onClick={signUp}>
          <label>Sign Up</label>
        </Link>
      </label>
      <ul>
        {errors.map((error, idx) => (
          <li key={idx}>{error}</li>
        ))}
      </ul>
      <label>
        Username or Email
        <input
          type="text"
          value={credential}
          onChange={(e) => setCredential(e.target.value)}
          required
        />
      </label>
      <label>
        Password
        <input
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </label>
      <div className="logInBttn">
        <button id='loginFormBttn' type="submit">Log In</button>
        <button id='loginGuestBttn' onClick={demoSubmit}>Continue as Guest</button>
      </div>
    </form>
  );
}
```

## Navigation 
```
 return (
    <ul className='navBar'>
        <NavLink exact to="/" id="logo">
            <img src='https://i.postimg.cc/cCj31P7X/avatars-zw-Nz-H3c8szb-ZEmg-D-h-APmvw-t500x500.jpg' alt="logoImg" id="logoImg"></img>
        </NavLink>
        {isLoaded && sessionLinks}
        <NavLink to="/beaches">
          <button id="beachesLink">
            Beaches
          </button>
        </NavLink>
    </ul>
  );
}
```

## Review Form 
``` 
return (
    <>
      <div className="reviewFormSection">
        <h1 className="reviewTitle">Create a review </h1>
        <form className="reviewForm" onSubmit={handleSubmit}>
          {hasSubmitted && validationErrors.length > 0 && (
            <div className="errorHandling">
              <div className="errorTitle">
                Lets fix these up before you're done! 👍:
              </div>
              <ul className="errors">
                {validationErrors.map((error) => (
                  <ul key={error} id="error">
                    <i className="fas fa-spinner fa-pulse"></i>
                    {error}
                  </ul>
                ))}
              </ul>
            </div>
          )}
          <label className="ratingLabel">Rating: </label>
          <div className="star-rating-container">
            {[...Array(5)].map((star, index) => {
              const ratingVal = index + 1;

              return (
                <label key={index}>
                  <input
                    type="radio"
                    id="radioBttn"
                    name="rating"
                    value={ratingVal}
                    onClick={() => setRating(ratingVal)}
                  />
                  <FaStar
                    className="star"
                    color={
                      ratingVal <= (hover || rating) ? "#ffc107" : "#e4e5e9"
                    }
                    size={20}
                    onMouseEnter={() => setHover(ratingVal)}
                    onMouseLeave={() => setHover(null)}
                  />
                </label>
              );
            })}
            <label> {!rating ? 0 : rating} / 5</label>
          </div>
          <label className="ratingLabel">Leave your thoughts: </label>
          <textarea
            placeholder="Start typing here..."
            id="reviewText"
            value={comment}
            onChange={(e) => setComment(e.target.value)}
          />
          <button id="reviewBttn" type="submit">
            Submit your review
          </button>
        </form>
      </div>
    </>
  );
}
```

## Reviews 
```
return (
    <>
      <h1>Reviews</h1>
      {!reviews.length &&
        <>
          <h2> Doest seem to be any reviews yet... why don't you start us off!</h2>
        </>
      }
      {sessionUser &&
        <CreateReviewModal />
      }
      {!sessionUser &&
      <div className='notLoggedIn'>
        <label>
          Want to leave a review?
        </label>
        <LoginFormModal />
      </div>
      }
      {reviews.length > 0 &&
        <>
          <table className='reviews-table'>
            <thead>
              <tr>
                <th>Name</th>
                <th>Rating</th>
                <th>Review</th>
              </tr>
            {reviews.map(review => {
              return (
                <tr key={review.id}>
                  <td className='reviewData'>{review.User.username}</td>
                  <td className='star-rating'>{review.rating} <FaStar color="#ffc107" /></td>
                  <td className='reviewData'>{review.comment}</td>
                  <td>
                    { sessionUser?.id === review.userId &&
                      (
                        <>

                            <button
                              id="deleteReview"
                              onClick={() => dispatch(thunkDeleteReview(review.id))}
                              className='deleteBttn'
                              >
                              <i className="fa-solid fa-trash"></i>
                            </button>

                        </>
                      )
                    }
                  </td>
                  </tr>
                )
              })}
            </thead>
          </table>
        </>
      }
    </>
  )
}
```

## Sign up 
```
 return (
    <div className="signFrom">
      <form className="signupForm" onSubmit={handleSubmit}>
        <h1 id="signupTitle">Sign up</h1>
        <ul>
          {errors.map((error, idx) => <li key={idx}>{error}</li>)}
        </ul>
        <label>
          Username
          <input
            type="text"
            value={username}
            onChange={(e) => setUsername(e.target.value)}
            required
          />
        </label>
        <label>
          Email
          <input
            type="text"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            required
          />
        </label>
        <label>
          Password
          <input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            required
          />
        </label>
        <label>
          Confirm Password
          <input
            type="password"
            value={confirmPassword}
            onChange={(e) => setConfirmPassword(e.target.value)}
            required
          />
        </label>
        <button id='signupBttn'type="submit">Sign Up</button>
      </form>
    </div>
  );
}
```




